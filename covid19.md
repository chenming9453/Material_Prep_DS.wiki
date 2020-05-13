library(CiteFuse,lib="/home/mc2792/R/x86_64-pc-linux-gnu-library/3.6")
library(scater,lib="/home/mc2792/R/x86_64-pc-linux-gnu-library/3.6")
library(SingleCellExperiment,lib="/home/mc2792/R/x86_64-pc-linux-gnu-library/3.6")
library(DT)
library(tidyr)
library(dplyr)
CITE1_sce = readRDS("/gpfs/loomis/scratch60/zhao/wd262/covid/citeseq/CiteFuse/CITE1_sce.rds")
CITE1_seu = readRDS("/gpfs/loomis/scratch60/zhao/wd262/covid/citeseq/seurat_obj/CITE1.rds")
CITE2_sce = readRDS("/gpfs/loomis/scratch60/zhao/wd262/covid/citeseq/CiteFuse/CITE2_sce.rds")
CITE2_seu = readRDS("/gpfs/loomis/scratch60/zhao/wd262/covid/citeseq/seurat_obj/CITE2.rds")

#CITE1_seurat
#names(x = CITE1_seu)
#colnames(x = CITE1_seu[[]])
#head(x = colnames(x = CITE1_seu)) #cell id
#head(x = CITE1_seu[[c('hash.ID')]]) #7374 cells

####sample 1 
#get the hashid from seurat
hash1 = data.frame(cell_id =colnames(x = CITE1_seu), hashid = CITE1_seu[[c('hash.ID')]]) #7347
hash1$cell_id = as.character(hash1$cell_id)
#get CITE1_sce cell id 
cite1 = data.frame(cell_id = paste0("CITE1_",colnames(CITE1_sce))) #5205
cite1$cell_id = as.character(cite1$cell_id)
cite_hash1 = cite %>% left_join(hash1,by="cell_id") #5205
cite_hash1$sample_id = "none"
cite_hash1$sample_id[which(cite_hash1$hash.ID=="anti-human-Hashtag-3-totalC")] = "NS1A"
cite_hash1$sample_id[which(cite_hash1$hash.ID=="anti-human-Hashtag-4-totalC")] = "NS1B"
cite_hash1$sample_id[which(cite_hash1$hash.ID=="anti-human-Hashtag-5-totalC")] = "TS5A"
cite_hash1$sample_id[which(cite_hash1$hash.ID=="anti-human-Hashtag-6-totalC")] = "TS5B"
cite_hash1$sample_id[which(cite_hash1$hash.ID=="anti-human-Hashtag-7-totalC")] = "TP7A"
cite_hash1$sample_id[which(cite_hash1$hash.ID=="anti-human-Hashtag-8-totalC")] = "TP7B"
CITE1_sce$doubletClassify_between_label = cite_hash1$hash.ID
CITE1_sce$sample_id_label = cite_hash1$sample_id
visualiseDim(CITE1_sce,dimNames = "TSNE_HTO",colour_by = "sample_id_label")
visualiseDim(CITE1_sce,dimNames = "UMAP_HTO",colour_by = "sample_id_label") + labs(title = "UMAP (HTO)")

####sample 2
hash2 = data.frame(cell_id =colnames(x = CITE2_seu), hashid = CITE2_seu[[c('hash.ID')]])
hash2$cell_id = as.character(hash2$cell_id)
cite2 = data.frame(cell_id = paste0("CITE2_",colnames(CITE2_sce))) 
cite2$cell_id = as.character(cite2$cell_id)
cite_hash2 = cite2 %>% left_join(hash2,by="cell_id") 
cite_hash2$sample_id = "none"
cite_hash2$sample_id[which(cite_hash2$hash.ID=="anti-human-Hashtag-3-totalC")] = "NS1A"
cite_hash2$sample_id[which(cite_hash2$hash.ID=="anti-human-Hashtag-4-totalC")] = "NS1B"
cite_hash2$sample_id[which(cite_hash2$hash.ID=="anti-human-Hashtag-5-totalC")] = "TS5A"
cite_hash2$sample_id[which(cite_hash2$hash.ID=="anti-human-Hashtag-6-totalC")] = "TS5B"
cite_hash2$sample_id[which(cite_hash2$hash.ID=="anti-human-Hashtag-7-totalC")] = "TP7A"
cite_hash2$sample_id[which(cite_hash2$hash.ID=="anti-human-Hashtag-8-totalC")] = "TP7B"
CITE2_sce$doubletClassify_between_label = cite_hash2$hash.ID
CITE2_sce$sample_id_label = cite_hash2$sample_id
visualiseDim(CITE2_sce,dimNames = "TSNE_HTO",colour_by = "sample_id_label")
visualiseDim(CITE2_sce,dimNames = "UMAP_HTO",colour_by = "sample_id_label") + labs(title = "UMAP (HTO)")

#merge sample 1 and sample 2
install.packages("remotes")
remotes::install_github("SydneyBioX/scMerge")
data('example_sce', package = 'scMerge')
batch_names<-unique(example_sce$batch)
sce_list<-list(example_sce[,example_sce$batch=='batch2'],
               example_sce[,example_sce$batch=='batch3'])
sce_combine<-sce_cbind(sce_list,batch_names=batch_names)

library(SingleCellExperiment)
example(SingleCellExperiment, echo=FALSE)
rbind(sce, sce)

#######################
#############good tutorial on SingleCellExperiment
##############https://kieranrcampbell.github.io/r-workshop-march-2019/#a_brief_tour_of_the_singlecellexperiment_package
#library(BiocManager)
#install(version = "3.10")
#BiocManager::install(c("SummarizedExperiment", "S4Vectors", "SingleCellExperiment", "scater", "scran"))
#library(devtools)
#devtools::install_github("SydneyBioX/CiteFuse@a86bba3") # for R vertdion 3.6.X
#little tutorial
altExpNames(CITE1_sce) # 'ADT' 'HTO'
CITE1_sce[, c(1,3,5)] # Subset to cells 1, 3, 5
CITE1_sce[c(2,4,6), ] # Subset to genes 2, 4, 6 
nrow(CITE1_sce)
ncol(CITE1_sce)
head(rownames(CITE1_sce)) # gene names
head(colnames(CITE1_sce))  # cell names = barcodes 
head(colData(CITE1_sce)) # cell specific metadata
colData(CITE1_sce)$SNF_W_louvain # get the metadata
head(rowData(CITE1_sce)) # gene specific metadata
names(assays(CITE1_sce)) #counts logcounts
table(colData(CITE1_sce)$SNF_W_louvain)
table(colData(CITE1_sce)$SNF_W_clust)
table(colData(CITE1_sce)$ADT_clust)
table(colData(CITE1_sce)$RNA_clust)
visualiseDim(CITE1_sce,dimNames = "TSNE_HTO") + labs(title = "tSNE (HTO)")
visualiseDim(CITE1_sce,dimNames = "UMAP_HTO") + labs(title = "UMAP (HTO)")
str(reducedDim(CITE1_sce, "UMAP_HTO"))
head(reducedDim(CITE1_sce, "UMAP_HTO"))
hto = altExp(CITE1_sce, "HTO")
assays(hto)$logcounts
head(metadata(CITE1_sce)[["SNF_W"]])
names(metadata(CITE1_sce))

