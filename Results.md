# Medium Resnext
## Weight Pruning
**Model:** python -m examples.lab --save_prefix=anneal-medium --dataset_for_classification=cifar_challenge --model_type=squeezenet --squeezenet_out_dim=100 --squeezenet_in_channels=3  --squeezenet_mode=next_fire --squeezenet_next_fire_groups=8 --squeezenet_pool_interval_mode=multiply  --squeezenet_base=256 --squeezenet_freq=3 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=9 --squeezenet_pool_interval=3 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=63 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply  --squeezenet_use_excitation --batch_size=64 --num_epochs=300 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=5   --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=prune_context  --save_every_epoch  --cuda

| Prune Percentage | Unpruned Parameters | Accuracy|
|------------------|---------------------|---------|
|1                 |2675858              |0.666    |
|10                |2432596              |0.67     |
|50                |1351466              |0.645    |
|60                |1081129              |0.593    |
|70                |810834               |0.43     |
|80                |540541               |0.128    |

# Shufflenet
## Weight pruning
**Model:**  --save_prefix=shufflenet --dataset_for_classification=cifar_challenge --model_type=squeezenet --squeezenet_out_dim=100 --squeezenet_in_channels=3 --squeezenet_mode=shuffle_fire --squeezenet_pool_interval_mode=multiply --squeezenet_base=1024 --squeezenet_freq=3 --squeezenet_num_fires=12 --squeezenet_pool_interval=3 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=256 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --squeezenet_use_excitation --batch_size=64 --num_epochs=300 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=5 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=prune_context --save_every_epoch --use_nograd --cuda

**Run terminated after 120 iterations**

| Prune Percentage | Unpruned Parameters | Accuracy|
|------------------|---------------------|---------|
|1                 |  34720507           | 0.782     |
|10                |    31564095          | 0.782    |
|50                |      17535642        |  0.782   |
|60                |        14028453      |  0.755   |
|70                |     10521323           | 0.647   |
|80                |          7014197          |   0.185     | 