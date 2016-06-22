The matcher is used to find the property that match with the array key to set the value.

By default the library use `Rafrsr\LibArray2Object\Matcher\CamelizeMatcher` to match properties.

Can use one of the following matcher:

##### Rafrsr\LibArray2Object\Matcher\CamelizeMatcher

Find the object property comparing the name of the array key and each object property using some camelCase rules.

- propertyName => property_name = `MATCH`
- propertyName => PropertyName = `MATCH`
- propertyname => Property_name = `MATCH`
- PropertyName = property_name = `MATCH`

##### Rafrsr\LibArray2Object\Matcher\IdenticalMatcher

Only match properties that the name are identical to array key.

##### Rafrsr\LibArray2Object\Matcher\LevenshteinMatcher

Compare two string using the levenshtein algorithm

- property => properti = `MATCH`

##### Rafrsr\LibArray2Object\Matcher\MapMatcher

Use a array map to match properies and array keys

````php
['propertyName'=>'arrayKey']
````

##### Rafrsr\LibArray2Object\Matcher\CallableMatcher

Provide a callback to use as matcher

## How use one of this matchers

````php
$array2Object = Array2ObjectBuilder::create()->setMatcher(new IdenticalMatcher())->build();
````

## Standalone matcher class

Can implements your own matcher class implementing `Rafrsr\LibArray2Object\Matcher\PropertyMatcherInterface`

````php
class CustomMatcher implements PropertyMatcherInterface
{
    /**
     * @inheritDoc
     */
    public function match(\ReflectionProperty $property, $givenName)
    {
        // TODO: Implement match() method.
    }
}
````
