

格式：key=value:effect
   effect 支持NoSchedule：表示K8S将不会把Pod调度到具有该污点的Node节点上
   PreferNoSchedule：表示K8S将尽量避免把Pod调度到具有该污点的Node节点上
   NoExecute：表示K8S将不会把Pod调度到具有该污点的Node节点上，同时会将Node上已经存在的Pod驱逐出去