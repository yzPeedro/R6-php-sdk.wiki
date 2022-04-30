
The class referring to the Player has some rules to be used correctly in your software, check below all the rules to use it

> **namespace:** <br> RainbowStats\RainbowStats\Stats;

<br>

## _Constructor()_

To initialize the Player class it is necessary that you have some values. In the class constructor, you need to inform two parameters: Authentication (an instance of the Authentication class) and a data array

| Parameters | Type | Required |
|--|--|--|
| authentication | Authentication | true
| data | array | true

#

**Authentication:** To get an instance of the Authentication class you can check the [_Authentication page_](https://github.com/yzPeedro/R6-php-sdk/wiki/Auhentication) of this documentation

**Data:** The data parameter is an array which has three functional keys.

| Array Key | Type | Required | Default Value
|--|--|--|--|
| username | string | true | null
| platform | string | true | null
| statistic_type | string | false | generic

#

The **username** key must receive the string value of the username of the user on which you want to get the information

```php 
$data['username'] = 'Mumiia661';
```

#

The **platform** key must receive the string value of the platform that player is in

```php 
$data['platform'] = 'pc';
```

> the plataform accepts as parameter: pc, xbl and psn

#

The **statistic_type** key must receive the desired return string valueIf you do not provide any return, the default will be **generic**

```php 
$data['statistic_type'] = ''; // receives generic
```

<br>

## _all()_

This method is responsible for returning all possible information about a given player. This method is extremely useful if you are developing a SPA.

```php 
$player = new Player($auth, [
    'username' => 'Mumiia661',
    'platform' => 'pc'
])

$player->all();
```

> This method is not recommended if you want to use an application with multiple pages or if you want to return a specific value regarding player statistics.

<br>

## _progression()_

This method is responsible for returning all player progression (level, lootbox_probability and total_xp)

```php 
$player = new Player($auth, [
    'username' => 'Mumiia661',
    'platform' => 'pc'
])

$player->progession();
```

<br>

## _aliases()_

This method is responsible for returning all information about the user's nick, such as their login username, username that appears in online matches and also information about the last moment the player was online.

```php 
$player = new Player($auth, [
    'username' => 'Mumiia661',
    'platform' => 'pc'
])

$player->aliases();
```

<br>

## _stats()_

This method is responsible for returning all relevant player statistics regarding game modes played, queues frequented, ranked played, KD and others.

```php 
$player = new Player($auth, [
    'username' => 'Mumiia661',
    'platform' => 'pc'
])

$player->stats();
```