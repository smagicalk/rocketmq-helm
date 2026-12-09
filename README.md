# RocketMQ Helm Charts

Fork of [smagicalk/rocketmq-helm](https://github.com/smagicalk/rocketmq-helm).

Helm repository URL:

```text
https://smagicalk.github.io/rocketmq-helm
```

## Published charts

| Chart | Latest chart version | Previous chart version | RocketMQ app version | Notes |
|---|---:|---:|---:|---|
| `rocketmq` | `12.7.3` | `12.7.2` | `5.5.0` | `12.7.3` fixes the fork examples link in the chart README; runtime templates are unchanged from `12.7.2`. |
| `rocketmq-cluster` | `12.7.3` | `12.7.2` | `5.5.0` | `12.7.3` fixes the fork examples link in the chart README; runtime templates are unchanged from `12.7.2`. |

Chart versions `12.7.0`, `12.7.1`, and `12.7.2` remain available in the repository index.

## Add the Helm repository

```shell
helm repo add rocketmq-repo https://smagicalk.github.io/rocketmq-helm
helm repo update rocketmq-repo
helm search repo rocketmq-repo --versions
```

Inspect a published chart before installing:

```shell
helm show chart rocketmq-repo/rocketmq --version 12.7.3
helm show chart rocketmq-repo/rocketmq-cluster --version 12.7.3
```

## Install `rocketmq`

```shell
helm upgrade --install rocketmq rocketmq-repo/rocketmq \
  --version 12.7.3 \
  --namespace rocketmq-demo \
  --create-namespace
```

## Install `rocketmq-cluster`

```shell
helm upgrade --install rocketmq rocketmq-repo/rocketmq-cluster \
  --version 12.7.3 \
  --namespace rocketmq-demo \
  --create-namespace
```

Override chart values with a reviewed values file, for example:

```shell
helm upgrade --install rocketmq rocketmq-repo/rocketmq \
  --version 12.7.3 \
  --namespace rocketmq-demo \
  --create-namespace \
  --values ./values.yaml
```

The charts currently use RocketMQ `5.5.0`. An upstream `5.5.1` binary release does not imply that an official `apache/rocketmq:5.5.1` image is available; verify the image tag before overriding `image.repository` or `image.tag`.
