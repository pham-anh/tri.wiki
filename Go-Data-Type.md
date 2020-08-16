# Array

* is an ordered sequence of elements of a single type
* fixed length
* indexed starting from 0

# Slice

* segment of an array
* dynamic length
* can be used without thinking about any array underneath

# for x, y := range someVar

This syntax iterates over an array, slice, map, channel...

We can ignore naming variables by using `_`

```
for _, y := range someVar {
    //...
}
```

