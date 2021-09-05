
# Architecture Details

## Block Styles

* Command w/ Blocking Completion: A Command sent to the Ozobot that blocks until it completes
  * w/ Default timeout (provide a timeout to assume completion in case completion isn't received)
* Command w/o Blocking:  Like the above, but not completion
* Reporter of State:  Reports some internal state (stored locally)
* Reporter of remote state (blocking):  Requests state and blocks until the state is received
  

<script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
<div class="mermaid">
        graph TD A[Client] --> B[Load Balancer] B --> C[Server01] B --> D[Server02]
</div>