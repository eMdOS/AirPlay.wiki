# AirPlay

## Usage Example

### Using Protocol Extension and Constraint

Assuming we have a class called `Player` which extends from `UIViewController`.

`AirPlayCastable` protocol:

```swift
protocol AirPlayCastable: class {
    func airplayDidChangeAvailability(notification: NSNotification)
}
```

`AirPlayCastable` extension and constraint:

```swift
extension AirPlayCastable where Self: Player {
    func registerForAirPlayAvailabilityChanges() {
        NSNotificationCenter.defaultCenter().addObserver(self, selector: "airplayDidChangeAvailability:", name: AirPlayAvailabilityChangedNotification, object: nil)
    }
    
    func unregisterForAirPlayAvailabilityChanges() {
        NSNotificationCenter.defaultCenter().removeObserver(self, forKeyPath: AirPlayAvailabilityChangedNotification)
    }
}
```

Then, in `Player` class...

**Registering:**

```swift
override func viewWillAppear(animated: Bool) {
    super.viewWillAppear(animated)
    registerForAirPlayAvailabilityChanges()
}
```

**Unregistering:**

```swift
override func viewWillDisappear(animated: Bool) {
    super.viewWillDisappear(animated)
    unregisterForAirPlayAvailabilityChanges()
}
```