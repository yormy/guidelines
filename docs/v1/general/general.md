# General

## Naming
No not use abbreviations

## Function parameters order
Big to small, required to optional


First the object to be changed
then the conditions
then the required 
finally the optional fields

Ie when changing the name of a user when active and optionally change their age
```
// Good
public function(User $user, bool $active, string $name, ?int $age = null)
```
