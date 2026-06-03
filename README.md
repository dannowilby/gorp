gorp
===

Gorp is a Raft [1] implementation built in Go. It includes all the essential features of a good Raft implementation: replication, config changes, status tracking, and more. A blog post going into detail about the development and more personal motivations can be found [here](https://medium.com/@dywilby/building-something-for-someone-you-love-b850111fb27a).

> Previously this project contained an interface for uploading files, serving as a local file store for my family. Now this project is focused on just being an implementation of Raft. The latest release with the interface can be found [here](https://github.com/dannowilby/gorp/releases/tag/r1.0.0), and a demo of it has been posted to [YouTube](https://www.youtube.com/watch?v=SxVlT8gQOqI).

![Go](https://github.com/dannowilby/gorp/actions/workflows/go.yml/badge.svg)

## Running gorp

### Quickstart
Start a local cluster by running `cd build && docker compose up`. This starts three instances hosted on `localhost:4234`, `localhost:4235`, and `localhost:4236`.

### Setting up your own cluster

#### Define your cluster
Copy `config.local.json` to `config.json`. This will be the master config list that each replica starts with to read its own attributes and to know where the other members are, edit accordingly.

#### Start an instance
Copy the built `gorp` binary and the master `config.json` to your target machine. Run gorp with the following command to specify its config and which replica in the config the machine is:
`gorp -config=config.json -id=<which replica this machine should be>`.

### Use it
Query any machine in the cluster at its user/http endpoints.
<details>
  <summary>API endpoints</summary>

---

__POST /api__

Submit a new log entry (write, update, delete) to the cluster.
  
Request body:
```json  
  {
      "type": "data",
      "message": {
        "path": "<path to file on server>",
        "blob": "<binary data>",
        "operation": "<write | update | delete>"
      }
  }
```

Response (200):
```json
  {
    "hash": "abc123...",
    "timestamp": "2024-01-01T00:00:00.000000000Z"
  }
```

__GET /status?hash=`<hash>`__

Poll for the status of a previously submitted log entry.

Response (200):
```json
{ "status": "<success|pending|failed>", "hash": "abc123..." }
```

__GET /file?path=`<path>`__

Read a file from the committed state machine.

Response (200):` <binary data>`

Response (404): "File not found."

__GET /files__

List all files in the data directory.

Response (200):
```json
["docs/hello.txt", "docs/world.txt"]
```
</details>

## Implemented features
- [x] **Message appending** - follower replicas need to be able to add new
  messages to the end of their log when the appropriate conditions are met
  (message term is valid, log is up-to-date, the previous message of both
  replicas match).
- [x] **Leadership consensus** - if a system is disturbed in some way, like a
  network partition or leader crash, then the system needs to recover in a
  timely way. This is done through an election.
- [x] **Log replication** - the follower logs needs to heal themselves to be
  up-to-date from the leader's logs. This is done through an inductive process.
- [x] **Config changes** - special messages can be passed that define updated
  network configurations. The new set of hosts in the configuration will be
  transitioned to while perserving the protocol invariants.
- [x] **Status tracking** - Raft sacrificies availability over consistency and
  partionability; this means that a message's status needs to be tracked by the
  user for success, in this project's case using unique hashes

## Roadmap
- [ ] **Architecture overhaul** - the current implementation uses a state machine pattern with separate definitions for each candidate, follower, and leader state. Actor-based architectures are more naturally expressed in Go and would allow for the removal of a decent amount of escape-hatching code that allows the state machine pattern to work here. 
- [ ] **Enhanced observability** - logs are currently piped to standard output. This solution works on small scales, but as the cluster grows, traces, logs, and metrics would better be analyzed through OTel-based obversation.

## References

[1] [In Search of an Understandable Consensus Algorithm (Extended
Version)](https://raft.github.io/raft.pdf), Diego Ongaro and John Ousterhout
