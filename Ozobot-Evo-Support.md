
# Architecture Details

## Block Styles

* Command w/ Blocking Completion: A Command sent to the Ozobot that blocks until it completes
  * w/ Default timeout (provide a timeout to assume completion in case completion isn't received)
* Command w/o Blocking:  Like the above, but not completion
* Reporter of State:  Reports some internal state (stored locally)
* Reporter of remote state (blocking):  Requests state and blocks until the state is received
  