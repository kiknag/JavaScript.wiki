# Frozen property
```javascript
var obj = {};

Object.defineProperty(obj, 'canBeDeleted', {
  value : 123,
  configurable : true //Allows you to make future changes
});

Object.defineProperty(obj, 'cannotBeDeleted', {
  value : 456,
  configurable : false //Doesn't allows you to make future changes, it's frozen
});
```

```
> delete obj.canBeDeleted
**true**

> delete obj.cannotBeDeleted
**false**
```