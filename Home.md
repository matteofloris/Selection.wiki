Welcome to the Selection wiki!
This is repository of scripts and TODOs for Positive Selection tests.

**Data**
1000 Genomes data:
Phase 3 v5 20130502:
ALL.chr{CHR}.phase3_shapeit2_mvncall_integrated_v5.20130502.genotypes.vcf.gz.vcfidx

## prepare data for Berg and Coop
### Download 1000G VCF files
<pre><code>wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/integrated_call_samples_v3.20130502.ALL.panel
for i in {1..22}
do
wget
ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.chr${i}.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz

wget
ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.chr${i}.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz.tbi
done
for POP in GBR TSI IBS CEU FIN
do
grep $POP integrated_call_samples_v3.20130502.ALL.panel > ${POP}.txt
done
</code></pre>

### calculate allele frequencies for [GBR TSI IBS CEU FIN]
<code><pre>for i in {1..22}
do
vcftools --gzvcf ALL.chr${i}.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz --freq --keep ${POP}.txt --out freq_${POP}_chr${i}
done
</code></pre>

###plink clumping of GWAS loci
<code><pre>
plink --bfile chr1.PASS.beagled.GoodSnps.GoodIndels --clump Trait517.input --clump-p1 0.00001 --clump-p2 0.01 --clump-r2 0.01 --clump-kb 20000 --out chr1.${TRAIT}.independent.test --clump-field P
</code></pre>