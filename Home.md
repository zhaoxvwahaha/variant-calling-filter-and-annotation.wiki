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
java -jar snpEff.jar databases | grep -i aedes > aedes.ref.list
```

```bash
less -S aedes.ref.list
```

```bash
java -Xmx8g -jar /home/zhaohailong/snpEff/snpEff.jar -v -stats ex1.html Aedes_albopictus /home/zhaohailong/population_structure/filtered_random_20_samples.vcf.gz > ex1.ann.vcf
```