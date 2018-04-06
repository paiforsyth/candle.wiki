# Resnet 164 (Cifar10)



## No pruning,
--save_prefix=resnet164 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_max_pool_size=2 --squeezenet_pooling_count_offset=0 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=200 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=2 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=group_prune_context --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --fire_skip_mode=zero_pad --cuda

(halted after first 100 iterations)

Test Accuracy: 0.9487


multiplies: 294972928

## Prune approx 20 % of masks via network slimming and retrain
--save_prefix=resnet164_slim08 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=200 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=2 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l1reg_context_slimming --enable_l1reg --squeezenet_bypass_first_last --prune_layer_mode=global --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --enable_pruning --prune_target_frac=0.8 --prune_unit=4 --prune_warmup_epochs=100 --fire_skip_mode=zero_pad --cuda

accuracy: 0.9516

unpruned masks 9272 / 11856

multiplies: 234471973
 

## Prune approx 30% masks via network slimming  and retrain
--save_prefix=resnet164_slim07 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=200 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=2 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l1reg_context_slimming --enable_l1reg --squeezenet_bypass_first_last --prune_layer_mode=global --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --enable_pruning --prune_target_frac=0.7 --prune_unit=4 --prune_warmup_epochs=100 --fire_skip_mode=zero_pad --cuda

test accuracy: 0.954

Unpruned masks: 8203.0 / 11856

multiplies: 205050865

## Prune approximately 70%  masks via network slimming and retrain

--save_prefix=resnet164_slim03 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=200 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=2 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l1reg_context_slimming --enable_l1reg --squeezenet_bypass_first_last --prune_layer_mode=global --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --enable_pruning --prune_target_frac=0.3 --prune_unit=12 --prune_warmup_epochs=100 --fire_skip_mode=zero_pad --cuda

multiplies: 90 873 576

Accuracy: 0.9461

## Prune Approximately 90% of masks via slimming

--save_prefix=resnet164_slim03 --dataset_for_classification=cifar10 --model_type=squeezenet --res_file=05_April_2018_Thursday_09_38_38resnet164_slim03_endofcycle_checkpoint_0 --resume_mode=standard --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=100 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l1reg_context_slimming --enable_l1reg --squeezenet_bypass_first_last --prune_layer_mode=global --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --enable_pruning --prune_target_frac=0.1 --prune_unit=21 --prune_warmup_epochs=0 --fire_skip_mode=zero_pad --cuda


multiplies: 24 499 118

accuracy: 0.9201

## Prune approx 99% of masks via weight slimming

--save_prefix=resnet164_slim03 --dataset_for_classification=cifar10 --model_type=squeezenet --res_file=05_April_2018_Thursday_09_38_38resnet164_slim03_endofcycle_checkpoint_0 --resume_mode=standard --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=100 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l1reg_context_slimming --enable_l1reg --squeezenet_bypass_first_last --prune_layer_mode=global --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --enable_pruning --prune_target_frac=0.01 --prune_unit=62 --prune_warmup_epochs=0 --fire_skip_mode=zero_pad --cuda

multiplies: 3468629

accuracy: 0.702

## prune approx 30% of masks via basic channel pruning, then retrain

--save_prefix=resnet164_basic_prune_07 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_bypass_first_last --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_max_pool_size=2 --squeezenet_pooling_count_offset=0 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=200 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=2 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=group_prune_context --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --fire_skip_mode=zero_pad --enable_pruning --prune_target_frac=0.7 --prune_warmup_epochs=100 --prune_unit=4 --cuda




multiplies: 129990890

accuracy: 0.9508


## prune approx 40% of masks via basic channel pruning, then retrain

--save_prefix=resnet164_basic_prune_06_retrain --resume_mode=standard --res_file=05_April_2018_Thursday_19_38_46resnet164_basic_prune_03_retrain_endofcycle_checkpoint_0 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_bypass_first_last --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_max_pool_size=2 --squeezenet_pooling_count_offset=0 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=100 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=group_prune_context --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --fire_skip_mode=zero_pad --enable_pruning --prune_target_frac=0.6 --prune_warmup_epochs=0 --prune_unit=5 --cuda

accuracy: 0.9505

77014421.0


## prune approx 70% of masks via basic channel pruning, then retrain
--save_prefix=resnet164_basic_prune_03_retrain --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_bypass_first_last --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_max_pool_size=2 --squeezenet_pooling_count_offset=0 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=200 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=2 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=group_prune_context --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --fire_skip_mode=zero_pad --enable_pruning --prune_target_frac=0.3 --prune_warmup_epochs=100 --prune_unit=12 --cuda



accuracy: 0.9394

multiplies: 29795987

## No pruning, (no weight decay)
--save_prefix=resnet164 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=200 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=2 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=group_prune_context --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --fire_skip_mode=zero_pad --cuda

test_error: 0.9364

multiplies: 294 972 928

## prune 20% of masks via network slimming starting on epoch 60  (no weight decay, lambda=10^(-6))

--save_prefix=resnet164 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=18 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=54 --squeezenet_pool_interval=18 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=128 --num_epochs=200 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=2 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l1reg_context_slimming --enable_l1reg --squeezenet_bypass_first_last --prune_layer_mode=global --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --enable_pruning --prune_target_frac=0.8 --prune_warmup_epochs=60 --fire_skip_mode=zero_pad --cuda


Test Error:  0.9357


multiplies: 189 069 994




# Shufflenet (Cifar10)
**Model**: --save_prefix=small_shufflenet_cifar10 --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_sr=0.25 --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=shuffle_fire --squeezenet_pool_interval_mode=multiply --squeezenet_base=224 --squeezenet_freq=9 --squeezenet_num_fires=24 --squeezenet_pool_interval=9 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=224 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --sgd_weight_decay=0.0001 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=no_context --save_every_epoch --use_no_grad --count_multiplies_every_cycle --cuda

Multiplies: 115 059 392.

Accuracy: 0.939 

# MSDNet without early exiting, without transitions, and without bottlenecking (CIFAR 10)
**Model**:--save_prefix=msd --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_skip_conv1 --squeezenet_mode=msd_fire --squeezenet_msd_growth_rate=24 --squeezenet_msd_num_scales=3 --squeezenet_disable_pooling --squeezenet_num_fires=14 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --sgd_weight_decay=0.0005 --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=no_context --save_every_epoch --use_no_grad --count_multiplies_every_cycle --cuda

Accuracy is 0.841.

parameters: 1660464

multiplies: 373370880


# Note: Multiply counts below are slightly wrong and need to be corrected


# Smallish Non-Bottleneck (Zag) Resnet (CIFAR 10)
## No Pruning
**Model**: --save_prefix=zag --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=zag_fire --squeezenet_pool_interval_mode=multiply --squeezenet_base=16 --squeezenet_freq=9 --squeezenet_num_fires=24 --squeezenet_pool_interval=9 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --sgd_weight_decay=0.0005 --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=no_context --save_every_epoch --use_no_grad --count_multiplies_every_cycle --cuda

Number of parameters: 597 882

Approx number of multiplies: 118 448 128

Accuracy: 0.8987.

## Early Exiting 

ARGFILE=./sh/argfiles/zag_small
RESUME_FILENAME=29_March_2018_Thursday_11_56_05zag_branchy_checkpoint_0
SAVE_PREFIX=zag_branch_eval
ENTROPY_THRESHOLD=0.5
REPORT_FILENAME=./reports/zag_branch_$ENTROPY_THRESHOLD
python -m examples.lab $(cat $ARGFILE)   --proxy_context_type=no_context  --    save_prefix=$SAVE_PREFIX  --resume_mode=standard  --get_forking_props_on_val  --res_file=${RESUME_FILENAME}  --count_multiplies --cuda  --                      squeezenet_use_forking --squeezenet_fork_after_chunks 0 1  --                   squeezenet_num_layer_chunks=3 --squeezenet_use_non_default_layer_splits --      squeezenet_layer_splits 0 3 12 --squeezenet_fork_early_exit   --                squeezenet_fork_entropy_threshold $ENTROPY_THRESHOLD   --batch_size=1 --cuda

Number of parameters: 613982

| Entropy Threshold| Average Aprox Number of multiplies | |
|------------------|---------------------|---------|
| 0                |125 378 560          | 0.8799  |
|0.2               |91440439             | 0.8669  |
|0.5               |69387919             |0.8334|
|2                 |13 756 612.          | 0.622   |


## Matrix Factorization

**Model ** --save_prefix=zag --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=zag_fire --squeezenet_zag_fire_dropout=0 --squeezenet_pool_interval_mode=multiply --squeezenet_base=16 --squeezenet_freq=9 --squeezenet_num_fires=24 --squeezenet_pool_interval=9 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --squeezenet_zag_dont_bypass_last --count_multiplies_every_cycle --factorize_use_factors --create_svd_rank_prop=0.7 --proxy_context_type=stdfactorize_context --save_prefix=zag_svd_svd_prop_0.7_retrained --resume_mode=standard --res_file=28_March_2018_Wednesday_16_2

Accuracy is 0.8735

Approx number of multiplies: 96579968




**Model** --save_prefix=zag --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=zag_fire --squeezenet_zag_fire_dropout=0 --squeezenet_pool_interval_mode=multiply --squeezenet_base=16 --squeezenet_freq=9 --squeezenet_num_fires=24 --squeezenet_pool_interval=9 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --squeezenet_zag_dont_bypass_last --res_file=28_March_2018_Wednesday_16_20_08zag_for_factorize_checkpoint_0 --resume_mode=standard --load_nonstrict --save_prefix=zag_svd --factorize_trained --proxy_context_type=stdfactorize_context --create_svd_rank_prop=1 --factorize_svd_rank_prop=0.6 --cuda

Accuracy is 0.866

Approx multplies: 82544384


**Model:** --save_prefix=zag --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=zag_fire --squeezenet_zag_fire_dropout=0 --squeezenet_pool_interval_mode=multiply --squeezenet_base=16 --squeezenet_freq=9 --squeezenet_num_fires=24 --squeezenet_pool_interval=9 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --squeezenet_zag_dont_bypass_last --count_multiplies_every_cycle --factorize_use_factors --create_svd_rank_prop=0.5 --proxy_context_type=stdfactorize_context --save_prefix=zag_svd_svd_prop_0.5_retrained --resume_mode=standard --res_file=28_March_2018_Wednesday_16_20_08zag_for_factorize_checkpoint_0_svd_factorize_0.5 --load_nonstrict --cuda

Approx number of multiplies: 66 436 224

Accuracy : 0.8483.



## l0 channel pruning (lambda=0.0000001)
**Model** : --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=zag_fire --squeezenet_zag_fire_dropout=0 --squeezenet_pool_interval_mode=multiply --squeezenet_base=16 --squeezenet_freq=9 --squeezenet_num_fires=24 --squeezenet_pool_interval=9 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l0reg_context --enable_l0reg --l0reg_lambda=0.0000001 --report_unpruned --use_all_params --save_every_epoch --use_no_grad --count_multiplies_every_cycle --cuda

Approx number of multiplies: 102780928

Accuracy: 0.9068

## l0 channel pruning (lambda=0.000001)

**Model:**

 --save_prefix=zag --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=zag_fire --squeezenet_zag_fire_dropout=0 --squeezenet_pool_interval_mode=multiply --squeezenet_base=16 --squeezenet_freq=9 --squeezenet_num_fires=24 --squeezenet_pool_interval=9 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l0reg_context --enable_l0reg --l0reg_lambda=0.000001 --report_unpruned --use_all_params --save_every_epoch --use_no_grad --count_multiplies_every_cycle --cuda


Approx number of multiplies: 92 035 072

Unpruned Masks: 137765

Accuracy: 0.9012

## l0 channel pruning (lambda = 0.00001)

**model**  --save_prefix=zag --dataset_for_classification=cifar10 --model_type=squeezenet --squeezenet_out_dim=10 --squeezenet_in_channels=3 --squeezenet_mode=zag_fire --squeezenet_zag_fire_dropout=0 --squeezenet_pool_interval_mode=multiply --squeezenet_base=16 --squeezenet_freq=9 --squeezenet_num_fires=24 --squeezenet_pool_interval=9 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=16 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l0reg_context --enable_l0reg --l0reg_lambda=0.00001 --report_unpruned --use_all_params --save_every_epoch --use_no_grad --count_multiplies_every_cycle --cuda


Unpruned masks: 41460.0

Accuracy is 0.8588

Approx number of multiplies: 72 782 848

# Small Bottleneck Resnet (Cifar 100)
## No Pruning
**Model:**--save_prefix=small_l0 --dataset_for_classification=cifar_challenge --model_type=squeezenet --squeezenet_out_dim=100 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=3 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=9 --squeezenet_pool_interval=3 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=64 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=group_prune_context --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --cuda

Accuracy:
0.662

Parameters:
297092

Approx Multiplies:
66 060 288


## Knowledge Transfer/ Distillation
**Model** --save_prefix=small --dataset_for_classification=cifar_challenge --model_type=squeezenet --squeezenet_out_dim=100 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=3 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=9 --squeezenet_pool_interval=3 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=64 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.2 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=group_prune_context --save_every_epoch --use_no_grad --report_unpruned --count_multiplies_every_cycle --born_again_enable --born_again_model_file=lab_saved_models/28_February_2018_Wednesday_03_06_33anneal-wider_checkpoint_1 --born_again_args_file=lab_argfiles/anneal-next-yet-wider-argsfile.sh --cuda

Accuracy:
0.68

Parameters:
297092

Approx Multiplies:
66 060 288


## l0 Norm Penalty with Concrete r.v. and Pruning only channels at bottleneck layers (lambda=0.00001)
**Model:**
--save_prefix=small_l0 --dataset_for_classification=cifar_challenge --model_type=squeezenet --squeezenet_out_dim=100 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=3 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=9 --squeezenet_pool_interval=3 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=64 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.1 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l0reg_context --enable_l0reg --l0reg_lambda=0.00001 --use_all_params --squeezenet_bypass_first_last --squeezenet_next_fire_bypass_first_last --save_every_epoch --use_no_grad --report_unpruned --squeezenet_freeze_hard_concrete_for_testing --count_multiplies_every_cycle --cuda

Accuracy:
0.579

Approx Multiplies:
44 199 936

## l0  norm pruning with concrete r.v. and pruning applied to all channels in all layers (lambda=0.000001)

--save_prefix=small_l0 --dataset_for_classification=cifar_challenge --model_type=squeezenet --squeezenet_out_dim=100 --squeezenet_in_channels=3 --squeezenet_mode=next_fire --squeezenet_next_fire_groups=1 --squeezenet_pool_interval_mode=multiply --squeezenet_base=64 --squeezenet_freq=3 --squeezenet_sr=0.25 --fire_skip_mode=simple --squeezenet_num_fires=9 --squeezenet_pool_interval=3 --squeezenet_conv1_stride=1 --squeezenet_conv1_size=3 --squeezenet_num_conv1_filters=64 --squeezenet_pooling_count_offset=0 --squeezenet_max_pool_size=2 --squeezenet_pool_interval_mode=multiply --batch_size=64 --num_epochs=120 --optimizer=sgd --sgd_momentum=0.9 --init_lr=0.1 --lr_scheduler=epoch_anneal --epoch_anneal_numcycles=1 --epoch_anneal_save_last --squeezenet_num_layer_chunks=1 --cifar_random_erase --proxy_context_type=l0reg_context --enable_l0reg --l0reg_lambda=0.000001 --use_all_params --save_every_epoch --use_no_grad --report_unpruned --squeezenet_freeze_hard_concrete_for_testing --count_multiplies_every_cycle --cuda

Accuracy:
0.489

Approx Multiplies: 
51757440.0

# Medium ResNext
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