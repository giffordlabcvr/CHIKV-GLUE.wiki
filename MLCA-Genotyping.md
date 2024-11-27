
To classify CHIKV sequences via maximum likelihood clade assignment (MLCA)-based genotyping, call the genotyping module from the GLUE console, for example:

```
Mode path: /
GLUE> project chikv
OK
Mode path: /project/chikv
GLUE> module chikvMaxLikelihoodGenotyper genotype file -f path/to/sequences/CHIKV.fasta 
```

Please note the above command sequence is equivalent to the following:

```
Mode path: /
GLUE> project chikv module chikvMaxLikelihoodGenotyper genotype file -f path/to/sequences/CHIKV.fasta 
```

* * * * *
