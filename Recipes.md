### Set entrypoint

Setting the entrypoint in a Docker image makes the image run the given command, taking any additional parameters as flags for that command.  Docker images provided by the community frequently don't use entrypoints like this, so we often build our own Docker images on top of the community ones with an entrypoint set.

However, we don't actually need to build a new image in order to set an entrypoint for Cali.  We can just set it in the task configuration:

```go
func init() {
	task := command.Task("maven")
	task.Conf.Entrypoint = []string{"mvn"}
}
```

### Ports

Exposing ports for a container can be done with some extra code using go-connections.

```go
import "github.com/docker/go-connections/nat"

func init() {
	command.Flags().StringP("port", "p", "8000", "Port to expose on host")
	command.BindFlags()
	task.SetInitFunc(func(t *cali.Task, args []string) {
		task.HostConf.PortBindings = nat.PortMap{
			nat.Port("8000/tcp"): []nat.PortBinding{
				{HostIP: "0.0.0.0", HostPort: cli.FlagValues().GetString("port")},
			},
		}
	})
}
```