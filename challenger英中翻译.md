1、训练
```
t2t-trainer  --data_dir=./data  --t2t_usr_dir=./  --problem=translate_enzh_token  --model=transformer  --hparams_set=transformer_base_single_gpu  --output_dir=./output1/ --job-dir=./output1/ --train_steps=200000
```

2、预测
```
t2t-decoder   --t2t_usr_dir=./   --data_dir=./data   --problem=translate_enzh_token   --model=$MODEL   --hparams_set=transformer   --output_dir=./output   --decode_hparams="beam_size=4,alpha=0.6"   --decode_from_file=./data/test.txt   --decode_to_file=translation.zh
```