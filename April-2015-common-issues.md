### Use of magic numbers (e.g. on capacity)
'''
def initialize
  @capacity = 6
end
'''
`6` is a numeric literal and its purpose in this statement is unclear.  Encapsulate in a constant:
```
DEFAULT_CAPACITY = 6

def initialize
  @capacity = DEFAULT_CAPACITY
end
```
### Defining attr_reader then accessing the instance variable directly.
```
attr_reader :capacity

def full?
  planes.count >= @capacity
end
```
Prefer delegating to the reader method (`planes.count >= capacity`) if it is defined, instead of accessing the instance variable.
### `if` / `elsif` with unrelated conditions
```
if stormy?
  fail 'Bad weather'
elsif full?
  fail 'Airport full'
else
  ...
end
```
prefer separate methods for validation, or use guard clauses:
```
fail 'Bad weather' if stormy?
fail 'Airport full if full?

...
```
* attr_accessor then setting with different method (do one or the other)
* ternaries returning booleans
* incomplete unit tests (too similar to feature tests)
* defining subject instead of using rspec subject
* use of block syntax in stubs instead of `.and_return`
* use before blocks to set up objects rather than repeat code
* vacuous tests (e.g.  `expect([true, false]).to include subject.stormy?` )
* Not encapsulating (e.g.  `expect([true, false]).to include subject.stormy?` )
* unnecessary code (e.g. `[:stormy, :sunny][[rand(10), 1].min]` )
* land/launch in both airport and plane
* mocking weather in feature tests with no stormy occurrence
* `.pop` vs `delete`