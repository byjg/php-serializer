---
sidebar_position: 2
---

# ObjectCopy class

The `ObjectCopy` class is a final utility class used to copy the contents from one object to another.

The target object doesn't need to have the same properties as the source object, as you can apply transformations 
that allow you to match the source and target.

```php
ObjectCopy::copy(
    object|array $source, 
    object|array &$target, 
    ?PropertyHandlerInterface $propertyHandler = null
): void
```

## Examples

### Copy contents from one object to another

```php
$source = [ "idModel" => 1 , "clientName" => "John", "age" => 30 ];
class Target
{
    public $idModel;
    public $clientName;
    public $age;
}

$target = new Target();
ObjectCopy::copy($source, $target);
```

### Copy from CamelCase properties to snake_case properties

```php
class Source
{
    public $idModel;
    public $clientName;
    public $age;
}

class Target
{
    public $id_model;
    public $client_name;
    public $age;
}

$source = new Source();
$source->idModel = 1;
$source->clientName = 'John';
$source->age = 30;

$target = new Target();
ObjectCopy::copy($source, $target, new CamelToSnakeCase());
```

### Copy from snake_case properties to CamelCase properties

```php
class Source
{
    public $id_model;
    public $client_name;
    public $age;
}

class Target
{
    public $idModel;
    public $clientName;
    public $age;
}

$source = new Source();
$source->id_model = 1;
$source->client_name = 'John';
$source->age = 30;

$target = new Target();
ObjectCopy::copy($source, $target, new SnakeToCamelCase());
```

### Copy contents and use a map to match properties

```php
class Source
{
    public $id_model;
    public $client_name;
    public $age;
}

class Target
{
    public $SomeId;
    public $SomeName;
    public $SomeAge;
}

$source = new Source();
$source->id_model = 1;
$source->client_name = 'John';
$source->age = 30;

$target = new Target();
ObjectCopy::copy(
    $source,
    $target,
    new PropertyNameMapper([
        "id_model" => "SomeId", 
        "client_name" => "SomeName", 
        "age" => "SomeAge"
    ])
);
```

### Property Mapping with Value Transformation

You can transform values during property copying by passing a closure to the property handler constructor:

```php
$source = new Source();
$source->id_model = 1;
$source->client_name = 'John';
$source->age = 30;

$target = new Target();

// Value transformation function
$valueHandler = function ($propertyName, $targetName, $value) {
    if ($targetName === 'clientName') {
        return strtoupper($value);
    }
    if ($targetName === 'age') {
        return $value + 1;
    }
    return $value;
};

// Apply both property mapping and value transformation
ObjectCopy::copy($source, $target, new SnakeToCamelCase($valueHandler));

// Result:
// $target->idModel = 1;
// $target->clientName = 'JOHN';
// $target->age = 31;
```

The `valueHandler` closure receives:
- `$propertyName`: The original property name from the source object
- `$targetName`: The mapped property name for the target (after applying the name mapping)
- `$value`: The value from the source object
- `$instance`: The complete source object instance, or the array for an array source (optional)

Example with date formatting:
```php
// Source has dates as strings, but target needs DateTime objects
$valueHandler = function ($propertyName, $targetName, $value) {
    if (in_array($targetName, ['createdAt', 'updatedAt']) && is_string($value)) {
        return new DateTime($value);
    }
    return $value;
};

ObjectCopy::copy($source, $target, new SnakeToCamelCase($valueHandler));
```

Example with access to other properties in the source object:
```php
// Use other properties from the source object when transforming values
$valueHandler = function ($propertyName, $targetName, $value, $source) {
    if ($targetName === 'fullName') {
        return $source->firstName . ' ' . $source->lastName;
    }
    return $value;
};

ObjectCopy::copy($source, $target, new PropertyNameMapper([
    "firstName" => "fullName"
], $valueHandler));
```

### Backed enum properties

When the target property, or the parameter of its setter, is typed with a backed enum (`Status`
or `?Status`), an `int` or `string` value is converted with `Status::from()`. This is how a
database row (`'status' => 'PAID'`) becomes `Status::Paid`. A value the enum does not have throws
a `ValueError`. `null` is copied as it is, and a type that also accepts a scalar
(`string|Status`) receives the value without conversion.

```php
<?php
enum Status: string
{
    case Paid = 'PAID';
}

class Payment
{
    public ?Status $status = null;
}

$payment = new Payment();
ObjectCopy::copy(['status' => 'PAID'], $payment);
// $payment->status === Status::Paid
```

A backed enum in the source is copied as its value, the way `Serialize` writes it, and is then
built again for a target typed with the enum. So every source (array or object, with or without
a property handler) gives the same result: `Status::Paid` in a `Status`/`?Status` property or
setter, and `'PAID'` in a `string|Status` property, a `stdClass` or an array.

### Writing many values into objects of the same class

`ObjectCopy::writerFor(string $className, string $name)` gives how `copy()` writes a value with that name into an
object of that class, resolved once per class and name:

- `[member, isSetter, enumClass]`: the setter (in any case), else the public property (exact case, else any case),
  and the backed enum it takes (`null` if none; an int or string value then takes `enumClass::from()`)
- `false`: the class has neither; `copy()` then writes the value only to a property the instance has (dynamic, or
  magic `__isset()`/`__set()`)

It is for code that fills many objects of the same class with the same rules as `copy()`, such as an entity
hydrator (byjg/micro-orm): resolve each name once, then write every object with it.

```php
<?php
use ByJG\Serializer\ObjectCopy;

class Product
{
    public $id;
    protected $price;
    public function setPrice($price) { $this->price = $price; }
}

ObjectCopy::writerFor(Product::class, 'price');     // ['setprice', true, null]: the setter
ObjectCopy::writerFor(Product::class, 'ID');        // ['id', false, null]: the public property, any case
ObjectCopy::writerFor(Product::class, 'missing');   // false

// Fill many products from rows, resolving each column once
$writers = [];
foreach ($rows as $row) {
    $product = new Product();
    foreach ($row as $name => $value) {
        $writer = $writers[$name] ??= ObjectCopy::writerFor(Product::class, $name);
        if ($writer === false) {
            continue;
        }
        [$member, $isSetter, $enum] = $writer;
        if ($enum !== null && (is_int($value) || is_string($value))) {
            $value = $enum::from($value);
        }
        if ($isSetter) {
            $product->{$member}($value);
        } else {
            $product->{$member} = $value;
        }
    }
    $products[] = $product;
}
```

The member name of a setter is `'set'` and the name given (`setprice`): PHP method names are case-insensitive.
See [How to fill the entities yourself](https://github.com/byjg/php-anydataset-db/blob/master/docs/entity-hydrator.md)
for a complete entity hydrator.

## Available Property Handler Classes

The library provides several built-in property handler classes for common transformations:

- **DirectTransform** - Identity mapping (no property name changes)
- **CamelToSnakeCase** - Converts camelCase to snake_case
- **SnakeToCamelCase** - Converts snake_case to camelCase
- **PropertyNameMapper** - Maps specific properties using a custom array

All property handlers support optional value transformation via a closure parameter.

For complete documentation including:
- Detailed usage examples for each handler
- Value transformation patterns
- Creating custom property handlers
- PropertyHandlerInterface reference
- Best practices and performance tips

See the **[Property Handlers Guide](propertyhandlers.md)**.

## Related Components

- [Property Handlers](propertyhandlers.md) - Complete guide to property transformation
- [ObjectCopyInterface](objectcopyinterface.md) - Interface for defining copyable objects
- [ObjectCopyTrait](objectcopytrait.md) - Trait implementing the interface methods
- [BaseModel](basemodel.md) - Abstract base class with copying functionality
- [DirectTransform](directtransform.md) - Base property handler class