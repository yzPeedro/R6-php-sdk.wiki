# Authentication

The authentication class is a class that has the purpose of controlling your API_KEY, that's why this class is required every time you want to create a new instance of the Player class. The Authentication class has getters and setters for its API_KEY, so you can set and get your API_KEY after having already built a new instance of the Authentication class, see the examples below:

Its API_KEY can be defined in the Authentication class constructor, as shown in the example below:

```php
// create new Authentication instance
$authentication = new Authentication('API_KEY');
```

#
to set your API_KEY referring to the authentication object you can use the setter method

```php
// create new Authentication instance
$authentication = new Authentication();

// set new api key
$authentication->setApiKey('API_KEY');
```


#
to get the API_KEY referring to the authentication object you can use the getter method

```php
// create new Authentication instance
$authentication = new Authentication('API_KEY');

// get api key
$key = $authentication->getApiKey();
```