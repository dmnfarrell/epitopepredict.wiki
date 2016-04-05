### Examples

```
#import
from epitopepredict import base, sequtils, analysis
#get list of predictors
print base.predictors 

#get data in genbank format into a dataframe
df = sequtils.genbank2Dataframe(genbankfile, cds=True)
#get data in fasta format
df = sequtils.fasta2Dataframe(fastafile)

#create tepitope predictor
P = base.getPredictor('tepitope')

#run prediction for 2 alleles and save results to savepath
alleles = ["HLA-DRB1*0101", "HLA-DRB1*0305"]
P.predictProteins(df,length=11,alleles=alleles,save=True,path=savepath)
#read previous results
res = pd.read_msgpack(file)
#set this data for the predictor
#assumes the data is for the right predictor, need to add checks...
P.data = res

#get binders from existing results (res is a DataFrame)
P.getBinders(data=res)
#get binders for an entire set of related proteins, i.e. in a genome
b = analysis.getAllBinders(path, method='tepitope', n=3)
#find clusters of binders in these results
cl = analysis.findClusters(b, method, dist=9, minsize=3)
```