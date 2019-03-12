### Storing and retrieving objects with localStorage
```localStorage.setItem('user', JSON.stringify(user));```

### Then to retrieve it from the store and convert to an object again:
```var user = JSON.parse(localStorage.getItem('user'));```

### If we need to delete all entries of the store we can simply do:
```localStorage.clear();```