- Use interface

  ```
  type CircuitBreaker[T any] interface
  ```

- Make all the conditions of state transitions customizable
  - Call a callback every time Counts changes
    - Even when only Requests increases (accepting a new request)
  - Replace ReadyToTrip with ReadyToOpen for the transition from Closed to Open
  - Add ReadyToClose to specify the condition of the transition from Half-Open to Closed
  - Add ReadyToReopen to specify the condition of the transition from Half-Open to Open
  - Remove MaxRequests

- Count in-flight requests
  - Add TotalInFlights to Counts
  - Replace Requests with TotalRequests

  ```go
  type Counts struct {
  	TotalRequests        uint32
  	TotalInFlights       uint32
  	TotalSuccesses       uint32
    	TotalFailures        uint32
  	TotalExclusions      uint32
  	ConsecutiveSuccesses uint32
  	ConsecutiveFailures  uint32
  }
  ```

- Add Counts as a parameter of OnStateChange to get the last counts before the state change


  ```go
  type Settings struct {
  	Name          string
  	Interval      time.Duration
  	BucketPeriod  time.Duration
  	Timeout       time.Duration
  	ReadyToOpen   func(counts Counts) bool
  	ReadyToClose  func(counts Counts) bool
  	ReadyToReopen func(counts Counts) bool
  	OnStateChange func(name string, from State, to State, counts Counts)
  	IsSuccessful  func(err error) bool
  	IsExcluded    func(err error) bool
  }
  ```
