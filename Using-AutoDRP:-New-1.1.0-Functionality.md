**Note:** This documentation is subject to change, since 1.1.0 is not published yet.
1.1.0 comes with new functionality that builds on existing features.

# autodrp.utils
Most of the new functionality comes in this package.

### QueryBuilder
The new `QueryBuilder` class allows you to construct combined `Q` objects easily. The syntax is relatively straightforward and takes identical syntax to Django's `QuerySets`.

#### Initialing a QueryBuilder
A `QueryBuilder` can be constructed like so:
```python
# Like this
query = QueryBuilder.where(cost__gte=5)
q_object = query.build()

# Or like this
query = QueryBuilder.where_not(cost__gte=5).build()
q_object = query.build()
```

The build method returns a Q object, which can then be used with Django's `QuerySet`.

#### Chaining QueryBuilder
`QueryBuilder` methods can be chained together. The methods, when chained together, are meant to describe what is happening with the QueryBuilder.

```python
query = QueryBuilder.where(
     cost__gte=5
).or_where(
     cost=None
).build()
```

#### Dynamic Arguments
`QueryBuilder` method arguments take keyword arguments. The value for these keyword arguments can be a function which itself takes keyword arguments.
```python
query = QueryBuilder.where(
     cost__gte=lambda **kwargs: kwargs.get('cost', 0)
).or_where(
     cost=None
).build(cost=10)
```

The `build` method takes keyword arguments, which are passed along to any functions used. Now, we can use the same `QueryBuilder` and simply change the value of the cost passed in.

#### Ignoring arguments if null
What if the dynamic argument returns none and we want to ignore that part of the query? Each method for constructing the query takes argument `ignore_no_args_eval`, and passing it in as a keyword argument with the value of true will mean that part of the query will be ignored if it evaluates to null.

In this example, it would build to filtering where cost is greater than null or where cost is null (an invalid query).
```python
query = QueryBuilder.where(
     cost__gte=lambda **kwargs: kwargs.get('cost')
).or_where(
     cost=None
).build()
```

This would only filter the cost value if the argument is passed into `build`.
```python
query = QueryBuilder.where(
     cost__gte=lambda **kwargs: kwargs.get('cost'),
     ignore_no_args_eval=True
).or_where(
     cost=None
).build()
```
This would query to see where cost is null only.

#### More about `build`
The `build` method is lazily evaluated and will only be evaluated when `build` or `filter_against` are called. Cacheable arguments will automatically be cached when possible.
```python
query = QueryBuilder.where(
     cost__gte=lambda **kwargs: kwargs.get('cost, 0') # This is not cached
).or_where(
     cost=None # The Q object generated for this part of the query will be cached since all arguments are static.
)

first_q = query.build(cost=5)
second_q = query.build(cost=5)

# Prints False
print(first_q == second_q)
```

If all arguments are static, then the resultant Q object will be cached for future calls to `build`.
```python
query = QueryBuilder.where(
     cost__gte=5 # The Q object generated for this part of the query will be cached since all arguments are static.
).or_where(
     cost=None # The Q object generated for this part of the query will be cached since all arguments are static.
)

first_q = query.build()
second_q = query.build()

# Prints True
print(first_q == second_q)
```

You can force the `build` method to ignore the cached result by passing in `ignore_cache=True`.
```python
first_q = query.build()
second_q = query.build(ignore_cache=True)

# Prints False
print(first_q == second_q)
```

#### Building a query (all chaining object methods)
`QueryBuilder` has a few methods to chain together a query.
```python
query = QueryBuilder.where(
     cost__gte=5
).or_where(
     cost=None
).and_not_where(
     cost__gte=100000
).or_where_not(
     is_available=False
).where_not_both(
     name__icontains='chocolate',
     name__icontains='ice'
).build()
```

This query will return everything where the cost is between 5 and 99,999, the cost is null, the item is not available, and where the name contains 'chocolate' or 'ice', but not both (so 'Chocolate Ice Cream' and 'Apple' would not be included in the results, but 'Chocolate-covered Apple' and 'Strawberry Ice Cream' would).

This can be expressed as a Q object like so:
```python
query = Q(cost__gte=500) | Q(cost=None) & ~Q(cost__gte=100000) | ~Q(is_available=False) & (Q(name__icontains='chocolate') & ~Q(name__icontains='ice')) | (Q(name__icontains='ice') & ~Q(name__icontains='chocolate'))
```

This syntax is difficult to understand, hence why `QueryBuilder` exists.

#### The `to_check` method
This method will convert a `QueryBuilder` into a check. The primary benefit of this is an easier to understand syntax when chaining Q objects (in comparison to `ModelAttributeCheck`).
```python
DRY_OJECT_PERMISSIONS = {
     'read': (
          QueryBuilder.where(
               inventor=lambda **kwargs: kwargs['request'].user
          ).or_where(
               cost=None
          ).to_check()
     )
}
```

It functions as a filter when used as an object permission check.

#### The `filter_against` method
It is essentially a short-cut method for filtering a queryset. It takes a queryset argument followed by keyword arguments.
```python
query = QueryBuilder.where(
     inventor=lambda **kwargs: kwargs['request'].user
).or_where(
     cost=None
)

filtered_queryset = query.filter_against(Merchandise.objects, request=request)
```

This is the same as doing:
```python
query = QueryBuilder.where(
     inventor=lambda **kwargs: kwargs['request'].user
).or_where(
     cost=None
)

filtered_queryset = Merchandise.objects.filter(query.build(request=request))
```

### EvalArgument
This class can be used in `ModelAttributeCheck` or `QueryBuilder` with a keyword argument. We can rewrite the above examples using `EvalArgument`:
```python
query = QueryBuilder.where(
     inventor=EvalArgument('request.user', 'request')
).or_where(
     cost=None
)

filtered_queryset = Merchandise.objects.filter(query.build(request=request))
```

It compiles a string you pass in, and requires any following arguments as a keyword argument passed in when running.

### filter_keyword_args
This is a decorator for a function/method that will filter out unaccepted arguments.
```python
def get_user_invented_merchandise(request):
     return request.user.merchandise_set.values_list('pk', flat=True)

query = QueryBuilder.where(
     pk=get_user_invented_merchandise
).or_where(
     cost__lte=lambda **kwargs: kwargs.get('cost', 0)
).build(cost=10, request=request) # Errors out, because get_user_invented_merchandise doesn't take a cost argument
```

This can be fixed like so:
```python
@filter_keyword_args()
def get_user_invented_merchandise(request):
     return request.user.merchandise_set.values_list('pk', flat=True)
```

Now, it won't error out when it takes `cost` as an argument.

# autodrp.checks
A new check, `QueryBuilderCheck` was added.

### QueryBuilderCheck
This can be initialized by `QueryBuilder`'s `to_check` method, or it can be initialized manually by passing in an unbuilt `QueryBuilder`. The check will call the `build` method of the passed in `QueryBuilder` (passing in only `request` as a keyword argument) and filter the request's queryset using the built `Q` object.
