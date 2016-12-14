Spodnji primer prikazuje uporabo modula genomereader.py

    import genomereader

    # Nalaganje genoma
    genome = genomereader.GenomeReader(
        '../chC_alignment_nematode/data/genome/caeJap1/chrUn.fa',
        '../chC_alignment_nematode/data/genes/caeJap1.augustusGene.txt')
    
    # Dostop do posameznih genov
    gene_1 = genome.gene_seq('g4420.t1')
    print(gene_1)

    # Dostop do enega (ničtega) eksona na genu g4420.t1
    exon_0 = genome.exons_seq('g4420.t1', 0)
    print(exon_0)

    # Dostop do vseh eksonov na genu g4420.t1
    exons = genome.exons_seq('g4420.t1')
    print(exons)

    # Dostop do celotnega genotipa kot niza znakov
    # POZOR ~150MB
    genotip = str(genome.genome)

    # Dostop do opisov genov
    # Vrne seznam slovarjev s podatki o genih na genotipu
    geni = genome.genes