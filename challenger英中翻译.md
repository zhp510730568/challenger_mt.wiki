1、训练
```
t2t-trainer  --data_dir=./data1  --t2t_usr_dir=./  --problem=translate_enzh_token  --model=transformer  --hparams_set=transformer_base_single_gpu  --output_dir=./output4/ --job-dir=./output4/ --train_steps=2000000 --hparams='batch_size=6000,max_length=100' --save_checkpoints_secs=3600 --schedule=train
```

2、预测
```
t2t-decoder   --t2t_usr_dir=./   --data_dir=./data   --problem=translate_enzh_token   --model=transformer  --hparams_set=transformer_big_single_gpu   --output_dir=./output2   --decode_hparams="beam_size=6,alpha=0.6"   --decode_from_file=./data/test.txt   --decode_to_file=translation.zh
```

3、生成提交结果
```
./wrap_xml.pl en ../../../../challenger_mt/mt/data/ai_challenger_MTEnglishtoChinese_testA_20180827_en.sgm Toy < ../../../../challenger_mt/mt/output1/decode/decode_output.sgm > decoder-output.sgp
```
注意：生成提交文件后缀必须是sgm。