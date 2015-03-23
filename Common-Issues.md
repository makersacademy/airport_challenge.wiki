

* it's good practice to refer to instance variables like @planes with the attr_reader you have created, so this line of code could be planes << plane

* Don't need plane1 here - when the plane is in the array it will just be the same as plane.  Ideally we should be failing with an error of our own when the plane is not in the array rather than leaving it to through a no method exception for nil when it is not present:

```ruby
  def plane_take_off(plane)
    fail 'Airport Empty' if @planes.empty?
    fail 'Stormy Weather' if stormy_weather?
    plane1 = @planes.delete(plane)
    plane1.take_off!
    plane1
  end
```

* also regarding above, better to call method just 'take_off'

* you shouldn't really be declaring variables here - they should be inside a before block

```ruby
feature 'Grand Finale: Good Weather' do
  airport = Airport.new
  planes = []
  6.times { planes << Plane.new }
```

* ensure test description matches what test actually does:

```ruby
    it 'can return the landed planes' do
      expect(subject.planes).to eq []
    end
```

* this could use a predicate, e.g. expect(subject).to be_flying

```ruby
expect(subject.flying?).to be true
```

* avoid magic numbers - prefer to set at some kind of CONSTANT, e.g. 

```ruby
class Airport
  DEFAULT_CAPACITY = 200
```
