To Do:
- [x] Replicate results of binarization paper (mostly)
- [x] Try more weight thresholding for cifar100 models. Try on shuffle net
- [x] test chanel-wise pruning for resnet
- [ ] Implement convolutional-group-wise (not channel-wise) channel pruning for resnext and shufflenet.
- [x] Implement automatic multiply counting
- [x] Investigate l0 norm penalty. First start with small models.
- [ ] Implement 2d kernel pruning (if I can find a solid argument for its efficiency)
- [ ] Implement matrix factorization (Could be harder to do with groups.  Probably need 1 factorization per group)
- [ ] Implement reporting of number of multiplies per layer type.  (Could be difficult.  How do we get it to classify bottleneck layers together, but separate from other conv2d layers. Could instead just present full report of multiplies for all layers at end of training)