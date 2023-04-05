|Description|Command to run| Who runs the training|Are the resulting model and logs uploaded to Google Drive|
|---|---|---|---|
|TransE without GCN      |`python run.py -name TransE_codex_s_no_GCN_model -score_func transe -init_dim 256 -embed_dim 256 -data codex-s -disable_gnn_encoder 1 -batch 512 -lr 0.001`|Max|Yes|
|Distmult without GCN    |`python run.py -name DistMult_no_GCN_model -score_func distmult -init_dim 256 -embed_dim 256 -data codex-s -disable_gnn_encoder 1 -batch 512 -lr 0.05`|Max|Yes|
|ConvE without GCN       |`python run.py -name ConvE_without_GCN_model -score_func conve -batch 512 -lr 0.001 -init_dim 256 -embed_dim 256 -data codex-s -disable_gnn_encoder 1 -k_w 16 -k_h 16`|Lukas|Yes|
|ConvKB without GCN      ||Raphael/Lukas||
|CTKGC without GCN       |`python run.py -name CTKGC_codex_s_no_GCN_model -score_func CTKGC -init_dim 256 -embed_dim 256 -data codex-s -disable_gnn_encoder 1 -batch 512 -lr 0.001`|Raphael|Yes|
|Unstructured without GCN|`python run.py -name Unstructured_no_GCN_model -score_func unstructured -init_dim 256 -embed_dim 256 -data codex-s -disable_gnn_encoder 1 -batch 512 -lr 0.001`|Max |Yes|
|TransE with GCN|
- `! python run.py -name TransE_with_GCN_model -score_func transe -data codex-s -batch 512 -lr 0.001 -gcn_layer 2 -gcn_dim 256 -init_dim 256 -embed_dim 256`
- `! python run.py -name TransE_with_GCN_model -score_func transe -data codex-s -batch 512 -lr 0.001 -gcn_layer 2 -gcn_dim 128 -init_dim 128 -embed_dim 128 -hid_drop 0.3`  |Alex/Justus|Yes|
|Distmult with GCN |`python run.py -name DistMult_with_GCN_model -score_func distmult -gcn_layer 2 -gcn_dim 256 -init_dim 256 -embed_dim 256 -data codex-s -batch 512 -lr 0.05`| Alex | Yes |
|ConvE with GCN       |`python run.py -name ConvE_with_GCN_model -score_func conve -batch 512 -lr 0.001 -gcn_layer 2 -gcn_dim 256 -init_dim 256 -embed_dim 256 -data codex-s -k_w 16 -k_h 16`|Alex|Yes|
|ConvKB with GCN      ||||
|CTKGC with GCN       |`python run.py -name CTKGC_with_GCN_model -score_func CTKGC -gcn_layer 2 -gcn_dim 256 -init_dim 256 -embed_dim 256 -data codex-s -batch 512 -lr 0.001`| Alex | Yes |
|Unstructured with GCN|`python run.py -name Unstructured_with_GCN_model -score_func unstructured -gcn_layer 2 -gcn_dim 256 -init_dim 256 -embed_dim 256 -data codex-s -batch 512 -lr 0.001`| Alex |Yes|