```bash
wget https://snpeff.blob.core.windows.net/versions/snpEff_latest_core.zip
```

```bash
unzip snpEff_latest_core.zip
```

-bash: unzip: command not found

```bash
conda install -c conda-forge unzip
```



```bash
cd snpEff
```

```bash
java -jar snpEff.jar databases | less
```

-bash: java: command not found

```bash
conda install -c conda-forge openjdk
```

```bash
java -version
```
openjdk version "22.0.1-internal" 2024-04-16

```bash
java -jar snpEff.jar databases | grep -i plasmodium >plasmodium.snpeff.list
```

```bash
wget https://datasetsnpeff.blob.core.windows.net/dataset/protocols.zip?sv=2019-10-10
```  #空文件

```bash
java -Xmx8g -jar snpEff.jar test.1KG.vcf >zhl.test.1KG.vcf
```

java.lang.RuntimeException: Property: 'test.1KG.vcf.genome' not found in config file '/home/zhaohailong/snpEff/snpEff.config'

```bash
java -jar snpEff.jar databases | grep -i aedes > aedes.ref.list
```

```bash
less -S aedes.ref.list
```

```bashjava -Xmx8g -jar /home/zhaohailong/snpEff/snpEff.jar -v -stats ex1.html Aedes_albopictus /home/zhaohailong/population_structure/filtered_random_20_samples.vcf.gz > ex1.ann.vcf
```