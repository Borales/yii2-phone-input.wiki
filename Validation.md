`
['phone', 'filter', 'filter' => [$this, 'normalizePhone']],
`

```php
public function normalizePhone($value) {
    $phone = preg_match("@[A-z]@u", $value);
    return !$phone ? $value : false;
}
```