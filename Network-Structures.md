# Resnet 164 30% of masked slimmed
(layer_chunk_0): Sequential(
    (conv1): Conv2d(3, 16, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (next_fire2): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecef507d30> [8.0 / 16 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee688828>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee66eef0> [10.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee674198>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee688470> [8.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire3): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee674ac8> [7.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee688cf8>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee688a58> [5.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee674518>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee688fd0> [3.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire4): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee5a9208> [4.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee5a9710>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee5a94a8> [1.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee5a9358>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee5a99e8> [1.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire5): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee66aa20> [16.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee665588>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee665cc0> [12.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee665390>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee6651d0> [12.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire6): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee52c7f0> [27.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee52ccf8>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee52ca90> [13.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee626278>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee52cfd0> [10.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire7): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee6264a8> [17.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee4eb048>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee626748> [8.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee568c88>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee568a20> [7.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire8): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee568eb8> [19.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee54e400>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee54e198> [14.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee54e940>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee54e6d8> [9.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire9): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee54eb70> [22.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee56d0b8>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee54ee10> [13.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee56d5f8>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee56d390> [9.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire10): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee56d828> [24.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee56dd30>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee56dac8> [10.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee5852b0>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee585048> [7.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire11): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee5854e0> [12.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee5859e8>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee585780> [12.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee585f28>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee585cc0> [14.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire12): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee59d080> [34.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee59d588>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee59d320> [14.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee59dac8>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee59d860> [13.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire13): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee59dcf8> [33.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee4f7240>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee59df98> [15.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee4f7780>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee4f7518> [13.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire14): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee4f79b0> [20.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee4f7eb8>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee4f7c50> [13.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee50a438>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee50a1d0> [15.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire15): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee50a668> [26.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fecee50ab70>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee50a908> [12.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece521e0f0>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fecee50ae48> [10.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire16): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece521e320> [30.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece521e828>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece521e5c0> [12.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece521ed68>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece521eb00> [13.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire17): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece521ef98> [34.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece522d4e0>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece522d278> [14.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece522da20>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece522d7b8> [15.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire18): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece522dc50> [40.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece523d198>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece522def0> [14.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece523d6d8>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece523d470> [14.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire19): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece523d908> [27.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece523de10>)
        (bn2): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece523dba8> [15.0 / 16 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5250390>)
        (bn3): ProxyBatchNorm2d: num_features=16. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5250128> [14.0 / 16 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(16, 64, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire20): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece52505c0> [40.0 / 64 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5250ac8>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5250860> [27.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51e3048>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5250da0> [27.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (maxpool20): MaxPool2d(kernel_size=(2, 2), stride=(2, 2), padding=(1, 1), dilation=(1, 1), ceil_mode=False)
    (next_fire21): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51e32b0> [45.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51e37b8>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51e3550> [27.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51e3cf8>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51e3a90> [13.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire22): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51e3f28> [59.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51f4470>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51f4208> [28.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51f49b0>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51f4748> [26.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire23): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51f4be0> [63.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5203128>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51f4e80> [27.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5203668>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5203400> [21.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire24): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5203898> [66.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5203da0>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5203b38> [28.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5214320>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece52140b8> [23.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire25): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5214550> [65.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5214a58>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece52147f0> [29.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5214f98>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5214d30> [30.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire26): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51a7208> [72.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51a7710>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51a74a8> [27.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51a7c50>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51a79e8> [29.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire27): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51a7e80> [70.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51b93c8>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51b9160> [28.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51b9908>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51b96a0> [27.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire28): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51b9b38> [69.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51c8080>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51b9dd8> [28.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51c85c0>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51c8358> [27.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire29): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51c87f0> [54.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51c8cf8>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51c8a90> [30.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51da278>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51c8fd0> [29.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire30): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51da4a8> [84.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51da9b0>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51da748> [29.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51daef0>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51dac88> [30.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire31): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece516d160> [81.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece516d668>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece516d400> [27.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece516dba8>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece516d940> [29.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire32): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece516ddd8> [51.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece517d320>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece517d0b8> [23.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece517d860>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece517d5f8> [27.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire33): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece517da90> [55.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece517df98>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece517dd30> [27.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece518e518>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece518e2b0> [23.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire34): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece518e748> [74.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece518ec50>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece518e9e8> [30.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51201d0>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece518ef28> [27.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire35): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5120400> [86.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5120908>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51206a0> [30.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5120e48>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5120be0> [31.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire36): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece512f0b8> [83.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece512f5c0>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece512f358> [31.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece512fb00>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece512f898> [26.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire37): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece512fd30> [85.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5142278>)
        (bn2): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece512ffd0> [30.0 / 32 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece51427b8>)
        (bn3): ProxyBatchNorm2d: num_features=32. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5142550> [30.0 / 32 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(32, 128, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire38): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=128. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51429e8> [97.0 / 128 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5142ef0>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5142c88> [60.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5150470>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5150208> [56.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (maxpool38): MaxPool2d(kernel_size=(2, 2), stride=(2, 2), padding=(1, 1), dilation=(1, 1), ceil_mode=False)
    (next_fire39): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51506d8> [154.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5150be0>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5150978> [62.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50e2160>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5150eb8> [47.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire40): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50e2390> [178.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50e2898>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50e2630> [61.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50e2dd8>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50e2b70> [59.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire41): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50f4048> [168.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50f4550>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50f42e8> [62.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50f4a90>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50f4828> [58.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire42): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50f4cc0> [165.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5104208>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50f4f60> [60.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5104748>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51044e0> [56.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire43): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5104978> [169.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5104e80>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5104c18> [60.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5115400>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5115198> [62.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire44): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5115630> [187.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece5115b38>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece51158d0> [62.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50a70b8>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece5115e10> [58.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire45): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50a72e8> [186.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50a77f0>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50a7588> [61.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50a7d30>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50a7ac8> [59.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire46): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50a7f60> [184.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50b94a8>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50b9240> [62.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50b99e8>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50b9780> [61.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire47): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50b9c18> [180.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50c9160>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50b9eb8> [63.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50c96a0>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50c9438> [57.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire48): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50c98d0> [174.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50c9dd8>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50c9b70> [62.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50d9358>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50d90f0> [63.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire49): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50d9588> [188.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50d9a90>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50d9828> [60.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece50d9fd0>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece50d9d68> [61.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire50): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece506b240> [177.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece506b748>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece506b4e0> [61.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece506bc88>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece506ba20> [60.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire51): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece506beb8> [172.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece507c400>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece507c198> [61.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece507c940>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece507c6d8> [62.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire52): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece507cb70> [170.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece508c0b8>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece507ce10> [62.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece508c5f8>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece508c390> [59.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire53): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece508c828> [168.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece508cd30>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece508cac8> [60.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece501e2b0>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece501e048> [62.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire54): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece501e4e0> [181.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece501e9e8>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece501e780> [61.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece501ef28>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece501ecc0> [60.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (next_fire55): NextFire(
      (seq): Sequential(
        (bn1): ProxyBatchNorm2d: num_features=256. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece502f198> [171.0 / 256 masks nonzero]
        (leaky_reu1): LeakyReLU(0.01, inplace)
        (squeeze_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(0, 0), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece502f6a0>)
        (bn2): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece502f438> [59.0 / 64 masks nonzero]
        (leaky_relu2): LeakyReLU(0.01, inplace)
        (group_conv): ProxyConv2d(conv_fn = <built-in method conv2d of type object at 0x7fed1e6bcb80>, stride = (1, 1), padding =(1, 1), dilation = (1, 1), groups = 1 ).  Weight provider =ExternChannel2DMask(child = <candle.proxy.IdentityProxy object at 0x7fece502fbe0>)
        (bn3): ProxyBatchNorm2d: num_features=64. Weight Proivder:
         BatchNorm2DMask child=<candle.proxy.IdentityProxy object at 0x7fece502f978> [58.0 / 64 masks nonzero]
        (leaky_relu3): LeakyReLU(0.01, inplace)
        (expand_conv): Conv2d(64, 256, kernel_size=(1, 1), stride=(1, 1))
      )
    )
    (dropout): Dropout(p=0)
    (final_convrelu): LeakyReLU(0.01)
    (final_conv): Conv2d(256, 10, kernel_size=(1, 1), stride=(1, 1))
  )
)
