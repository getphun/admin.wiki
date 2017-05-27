Adalah helper HTML. Helper ini hanya memiliki satu tambahan fungsi global untuk saat ini:

## array_to_attr($attrs)

Adalah fungsi yang bertugas mengubah array menjadi attribute

```php
/**
 * @param array $attrs name-value pair array yang akan diconvert menjadi attribute html
 * @return string
 */

$attrs = [
    'id' => 'field-name',
    'name' => 'name',
    'class' => 'form-control',
    'data-target' => '#name'
];

deb( array_to_attr($attrs) );
// id="field-name" name="name" class="form-control" data-target="#name"
```