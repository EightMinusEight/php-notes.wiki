[<= Back](https://github.com/EightMinusEight/php-notes/wiki)



- [Useful Code Samples](#useful-code-samples)
- [Architecture](#architecture)
    - [Business logic should be in service class](#business-logic-should-be-in-service-class)
- [Arrays](#arrays)
  - [Unset values fromo deeply-nested arrays](#unset-values-fromo-deeply-nested-arrays)
  - [Dealing with deeply-nested arrays](#dealing-with-deeply-nested-arrays)
    - [data\_fill()](#data_fill)
    - [data\_get()](#data_get)
- [Other](#other)
  - [Customize how your exceptions are rendered](#customize-how-your-exceptions-are-rendered)
  - [Use through instead of map when using pagination](#use-through-instead-of-map-when-using-pagination)



# Useful Code Samples



# Architecture


### Business logic should be in service class

A controller must have only one responsibility, so move business logic from controllers to service classes.

```php
Bad:

    public function store(Request $request)
    {
        if ($request->hasFile('image')) {
            $request->file('image')->move(public_path('images') . 'temp');
        }
        
        ...
    }

Good:

    public function store(Request $request)
    {
        $this->articleService->handleUploadedImage($request->file('image'));
    
        ...
    }
    
    class ArticleService
    {
        public function handleUploadedImage($image): void
        {
            if (!is_null($image)) {
                $image->move(public_path('images') . 'temp');
            }
        }
    }
```







# Arrays


## Unset values fromo deeply-nested arrays

Let's take a look at how the data_forget helper works:

$data = [
  'people' => [
    'john' => ['address' => '123 main', 'state' => 'nc'],
    'michael' => ['address' => '34 east 5th', 'state' => 'ny']
  ]
];
 
data_forget($data, 'people.*.address');

## Dealing with deeply-nested arrays

If you have a complex array, you can use `data_get()` helper function to retrieve a value from a nested array using "dot" notation and wildcard.

```php
    $data = [
      0 => ['user_id' => 1, 'created_at' => 'timestamp', 'product' => {object Product}],
      1 => ['user_id' => 2, 'created_at' => 'timestamp', 'product' => {object Product}],
      2 => etc
    ];
     
    // Now we want to get all products ids. We can do like this:
    data_get($data, '*.product.id');
     
    // Now we have all products ids [1, 2, 3, 4, 5, etc...]

In the example below, if either `request`, `user` or `name` are missing then you'll get errors.

    $value = $payload['request']['user']['name'];
     
    // The data_get function accepts a default value, which will be returned if the specified key is not found.
      
    $value = data_get($payload, 'request.user.name', 'John')
```



### data_fill()

The data_fill function fills in missing data in an array or object using "dot" notation. This is useful for setting default values.

```php
$data = ['product' => ['name' => 'Desk']];
data_fill($data, 'product.price', 100);

print_r($data); // Outputs: ['product' => ['name' => 'Desk', 'price' => 100]]
```


### data_get()

The data_get function retrieves a value from a nested array or object using "dot" notation. This is useful for accessing deeply nested data structures.

```php
$data = ['product' => ['name' => 'Desk', 'price' => 100]];
$name = data_get($data, 'product.name');

echo $name; // Outputs: Desk
```



# Other









## Customize how your exceptions are rendered

You can customize how your exceptions are rendered by adding a 'render' method to your exception.

For example, this allows you to return JSON instead of a Blade view when the request expects JSON.

```php
    abstract class BaseException extends Exception
    {
        public function render(Request $request)
        {
            if ($request->expectsJson()) {
                return response()->json([
                    'meta' => [
                        'valid'   => false,
                        'status'  => static::ID,
                        'message' => $this->getMessage(),
                    ],
                ], $this->getCode());
            }
     
            return response()->view('errors.' . $this->getCode(), ['exception' => $this], $this->getCode());
        }
    }

    class LicenseExpiredException extends BaseException
    {
        public const ID = 'EXPIRED';
        protected $code = 401;
        protected $message = 'Given license has expired.' 
    }
```


## Use through instead of map when using pagination

When you want to map paginated data and return only a subset of the fields, use `through` rather than `map`. The `map` breaks the pagination object and changes it's identity. While, `through` works on the paginated data itself

```php
    // Don't: Mapping paginated data
    $employees = Employee::paginate(10)->map(fn ($employee) => [
        'id' => $employee->id,
        'name' => $employee->name
    ])
     
    // Do: Mapping paginated data
    $employees = Employee::paginate(10)->through(fn ($employee) => [
        'id' => $employee->id,
        'name' => $employee->name 
    ])
```





