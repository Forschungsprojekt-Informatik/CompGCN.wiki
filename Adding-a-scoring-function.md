# How to add score-functions

## Step 1) Implement the Score-function in model.py

In the file model.py add the following class at the bottom
```python
#Documentation
class CompGCN_XXXX(CompGCNBase):  
	#XXXX = Name of Score-function
   def __init__(self, edge_index, edge_type, params=None):  
      super(self.__class__, self).__init__(edge_index, edge_type, params.num_rel, params) 
      self.drop = torch.nn.Dropout(self.p.hid_drop)
 

   
   #Documentation
   def forward(self, sub,rel):  
      sub_emb, rel_emb, all_ent = self.forward_base(sub, rel, self.drop,self.drop)
	  #sub_emb = h
	  #rel_emb = r
	  #output: should be the size of [all_ent.size, 1]
	  return (output)  
```

In this class you can add your Score-function in def forward() function.
In the init function we init the base Class which is CompGCN_Base and use the it to init our components that are used in the scoring function.

In the forward function we implement our scoring function, the output of our scoring function has to be batch_size x num_ent (Number of Entities).
It is important to note that output tensor should be a list of percentages of a node being the correct relation.

## Step 2) add your Model in run.py
Then if you want to train your model / score-function. You have to add your model / score-function, in the function add_model() in the file run.py as follows:
```python
def add_model(self, model, score_func):  
   """  
   ...
   
   """  
   model_name = '{}_{}'.format(model, score_func)  
  
   if   model_name.lower()    == 'compgcn_transe':   model = CompGCN_TransE(self.edge_index, self.edge_type, params=self.p)  
   elif model_name.lower()    == 'compgcn_distmult':     model = CompGCN_DistMult(self.edge_index, self.edge_type, params=self.p)  
   elif model_name.lower()    == 'compgcn_conve':    model = CompGCN_ConvE(self.edge_index, self.edge_type, params=self.p)  
   elif model_name.lower() == 'compgcn_convkb':    model = CompGCN_ConvKB(self.edge_index, self.edge_type, params=self.p)  
   """
   Here we can add our Model with the score-function
   Where XXXX is the name of our score-function
   """
   elif model_name.lower() =='compgcn_XXXX':    model = CompGCN_XXXX(self.edge_index, self.edge_type, params=self.p)  
   else: raise NotImplementedError  
  
   model.to(self.device)  
   return model
```

## Step 3) Run your Model
```cmd
python run.py -score_func XXXX -init_dim 100 -data codex-s
```