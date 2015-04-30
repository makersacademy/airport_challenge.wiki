* (maciejk77) gotta ensure class and file names match ...

* avoid using terms that sound like questions when setting instance variables (Munded)

```ruby
  def has_landed
    @landed = true
  end
```

(rubocop suggests updating to land? which is the wrong suggestion - wonder if we can fix that)

* it's good practice to refer to instance variables like @planes with an attr_reader, so we can replace `@planes << plane` with `planes << plane` (GJMcGowan)

* (GJMcGowan) Don't need plane1 below - when the plane is in the array it will just be the same as plane.  Ideally we should be failing with an error of our own when the plane is not in the array rather than leaving it to through a no method exception for nil when it is not present:

```ruby
  def plane_take_off(plane)
    fail 'Airport Empty' if @planes.empty?
    fail 'Stormy Weather' if stormy_weather?
    plane1 = @planes.delete(plane)
    plane1.take_off!
    plane1
  end
```

* (GJMcGowan) also regarding above, better to call method just 'take_off'

* (GJMcGowan) you shouldn't really be declaring variables here - they should be inside a before block

```ruby
feature 'Grand Finale: Good Weather' do
  airport = Airport.new
  planes = []
  6.times { planes << Plane.new }
```

* (GJMcGowan) ensure test description matches what test actually does:

```ruby
    it 'can return the landed planes' do
      expect(subject.planes).to eq []
    end
```

* (GJMcGowan) this could use a predicate, e.g. expect(subject).to be_flying

```ruby
expect(subject.flying?).to be true
```

(could rubocop detect the above for us?)

* avoid magic numbers - prefer to set at some kind of CONSTANT, e.g. 

```ruby
class Airport
  DEFAULT_CAPACITY = 200
```

* can have specs refer to constants to DRY out spec e.g. Airport::DEFAULT_CAPACITY
