Shinobi comes bundled with custom template methods to easily check for permissions and roles from within your view files.

`can($permissions)`
-------------------

```php
@can('create.blog.post')
    Do whatever
@else
    Do something else
@endcan
```

`canatleast($permissions)`
--------------------------

```php
@canatleast(['edit.blog.post', 'create.blog.post'])
    Do whatever
@else
    Do something else
@endcanatleast
```

`role($role)`
-------------

```php
@role('admin')
    Do whatever
@else
    Do something else
@endrole
```