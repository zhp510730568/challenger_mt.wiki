1、训练

2、预测
t2t-decoder   --t2t_usr_dir=./   --data_dir=./data   --problem=translate_enzh_token   --model=$MODEL   --hparams_set=transformer   --output_dir=./output   --decode_hparams="beam_size=4,alpha=0.6"   --decode_from_file=./data/test.txt   --decode_to_file=translation.zh