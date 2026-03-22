# Engineering Vanilla-Flavored Blue-Glowing Beer: A Complete Genetic Engineering Workflow

## Overview

This document outlines the complete genetic engineering workflow I developed to create a novel beer with two unique properties: natural vanilla flavoring and blue fluorescence under UV light. This project demonstrates practical synthetic biology techniques, from initial concept to plasmid construction, using *Saccharomyces cerevisiae* (brewer's yeast) as the host organism.

**Project Goals:**
- Create beer that tastes like vanilla naturally (no artificial additives)
- Add blue fluorescent properties for novelty appeal
- Use food-safe, genetically modified yeast as the production organism

---

## 1. Research & Concept Development

### Initial Concept
The project began with a simple question: "Can we engineer yeast to produce both vanilla flavor and fluorescence?" This required identifying:
- Natural vanillin biosynthesis pathways
- Compatible fluorescent proteins
- Suitable host organisms

### Literature Review
I conducted extensive research on vanillin biosynthesis, focusing on studies that had successfully engineered microbial production systems. The key breakthrough came from finding *[De novo biosynthesis of vanillin in fission yeast (Schizosaccharomyces pombe) and baker's yeast (Saccharomyces cerevisiae) ](https://pubmed.ncbi.nlm.nih.gov/19286778/)* demonstrating vanillin production in *S. cerevisiae* through the phenylpropanoid pathway.
<div align="center">
    <img src="./Pictures/vanillinpathway.jpg" alt="Vanillin Biosynthesis Pathway">
</div>

**Key Finding:** The vanillin biosynthesis pathway had been successfully demonstrated in brewer's yeast, making it an ideal host organism for both fermentation and genetic modification.

### Target Pathway Identification
Based on the literature, I identified the essential genes for vanillin biosynthesis:
- **3DSD** (3-dehydroshikimate dehydratase) - Converts precursors in the shikimate pathway
- **ACAR** (Aromatic carboxylic acid reductase) - Key reduction step in vanillin synthesis
- **OMT** (O-methyltransferase) - Methylation reactions in phenylpropanoid metabolism
- **UGT** (UDP-glucosyltransferase) - Glucose conjugation for stability and transport

---

## 2. Planning & Design

### Host Organism Selection
**Chosen Host:** *Saccharomyces cerevisiae* (Brewer's yeast)

**Rationale:**
- Already used in beer production (food-safe)
- Well-characterized genetics and transformation protocols
- Robust growth in fermentation conditions
- Existing metabolic machinery for aromatic compound production

### Base Plasmid Selection
I selected **Addgene plasmid #46815** as the backbone for this project.

**Key Features:**
- Designed specifically for *S. cerevisiae*
- Contains essential cloning elements
- A few different Multiple cloning site (MCS) for gene insertion

**Resource:** [Addgene Repository](https://www.addgene.org/) - The world's largest repository of research plasmids

### Gene Sourcing Strategy
For each required protein, I used [UniProt](https://www.uniprot.org/) to:
- Find protein sequences and functional annotations (e.g., search ACAR)
- Identify optimal gene variants from different organisms 
    - Some encodings of genes have better expression in different organisms with different cellular machinery
    - In this case, we can filter for genes that are tagged with our target organism *Saccharomyces cerevisiae*
- Download gene sequences for synthesis to your project folder

---

## 3. Understanding Plasmid Biology: The Molecular "USB Drive"

### DNA as Programming Language
Think of genetic engineering like programming a computer, but instead of code, we use DNA sequences that tell cells how to make specific proteins. Just as a computer runs software to perform tasks, cells "run" genes to produce proteins that carry out biological functions with their unique 3D shapes.

### Plasmids vs. Chromosomal DNA
**Bacterial/Yeast Chromosomes:**
- Like the cell's main hard drive
- Contains essential genes for survival
- Difficult to modify directly

**Plasmids:**
![Plasmid Diagram](/Pictures/addgene-plasmid-46815-sequence-66300.png)
- Like external USB drives
- Small, circular DNA molecules
- Enable yeast to promote genetic diversity and adaptation
- Can be modified to carry "bonus" genes for special functions in the host organism
    - Splice into the plasmid at a 'restriction site' (a sequence that some enzymes recognize and can cut at) and then re-ligate the plasmid back together with the new gene inserted
    - Once we modify the plasmid, we can introduce it to the yeast which will uptake and express the new genes, giving the yeast new properties (like producing vanillin or fluorescing under UV light)
- Perfect vehicles for genetic modifications

### The Multiple Cloning Site (MCS): The Genetic "Socket"

![MCS Example](/Pictures/MCS.png)

The Multiple Cloning Site is like a universal adapter with multiple different 'restriction sites' in close proximity. It contains recognition sequences for various restriction enzymes - molecular scissors that cut DNA at specific sequences. This allows us to:

1. **Cut open** the plasmid at a chosen site
2. **Insert** our new genes (by ensuring the ends of the gene cassette have compatible sequences for ligation)
3. **Seal** the plasmid back together

Think of it like carefully disassembling a model train track, adding new sections, and reconnecting everything to run the expanded route.

---

## 4. Plasmid Construction Process

### Step 1: Base Plasmid Preparation
Starting with Addgene plasmid #46815 shown above, I identified the optimal insertion sites within the MCS for my gene cassette.

### Step 2: Promoter Addition
**Component:** Strong constitutive promoter

![Promoter](/Pictures/Promoter.png)

**Function:** Acts like an "ON" switch, telling the cell when and how strongly to express the following genes. Think of it as the volume control for gene expression. For this project, I chose a promoter that is "always on" to ensure continuous production of vanillin and fluorescence during fermentation.

### Step 3: Gene Spacer (P2A Sequence)
**Component:** P2A self-cleaving peptide

![P2A Spacer](/Pictures/P2a.png)

**Function:** This clever molecular tool allows multiple proteins to be made from a single mRNA transcript, but then separates them into individual functional proteins. It's like writing multiple programs in one file, but having them separated into different functions that will create distinct 3D structures (proteins) as part of our final product. This is crucial as these are what transform inputs in the cell of the yeast into the desired outputs shown in our synthesis pathway (vanillin and fluorescence).

### Step 4: Selection Marker
**Component:** Kanamycin resistance gene (KanR)

![Kanamycin Resistance](/Pictures/Kan.png)

**Function:** Allows identification of successfully transformed yeast by growing them on kanamycin-containing media. Only cells with the plasmid survive. This gives a shield to all of the yeast that have successfully taken up our genes and will be good for production.

### Step 5: Sequential Gene Integration
I systematically added each gene to create the complete pathway:

1. **CFP** (Cyan Fluorescent Protein) - Blue fluorescence reporter
2. **AMF1** (Ammonium transporter) - Nitrogen metabolism support
3. **3DSD** (3-dehydroshikimate dehydratase) - Pathway enzyme
4. **ACAR** (Aromatic carboxylic acid reductase) - Key vanillin synthesis enzyme
5. **OMT** (O-methyltransferase) - Methylation reactions
6. **UGT** (UDP-glucosyltransferase) - Glucose conjugation

While order doesn't matter for the function of the genes, I arranged them in a logical sequence to facilitate cloning and ensure proper expression levels. If you need to change the order or distribution of the genes (i.e. 2:1 ratio of pathway genes to reporter genes), you can easily do so by cutting and pasting the gene cassettes in the plasmid design software.

### Final Constructed Plasmid
![Complete Plasmid](/Pictures/46815,%20CFP,%20AMF1,%203DSD,%20ACAR,%20OMT,%20UGT.png)

**Total Size:** 14,826 base pairs
**Key Features:**
- Complete vanillin biosynthesis pathway
- Blue fluorescent reporter
- Metabolic support genes
- Antibiotic selection system

---

## 5. The Vanillin Biosynthesis Pathway

### Metabolic Engineering Strategy
The engineered pathway converts natural yeast metabolites into vanillin through a series of enzymatic steps:

1. **Substrate Generation:** Enhanced aromatic amino acid production via 3DSD
2. **Core Pathway:** ACAR and OMT work together to convert phenylpropanoid precursors to vanillin
3. **Product Stabilization:** UGT adds glucose groups to vanillin for stability and transport
4. **Metabolic Support:** AMF1 ensures adequate nitrogen for amino acid biosynthesis

### Pathway Advantages
- **Natural Production:** No artificial vanilla additives required
- **Food Safety:** All enzymes from natural sources
- **Scalable:** Can be optimized for commercial production
- **Sustainable:** Reduces dependence on vanilla bean harvesting

---

## 6. Yeast Transformation & Selection

### Transformation Protocol
Once the plasmid is constructed (typically synthesized by specialized companies), the next step is introducing it into yeast cells:

1. **Cell Preparation:** Yeast cells are made "competent" (able to take up DNA by opening holes in their cell walls through heat shock or electroporation)
2. **DNA Introduction:** Plasmid DNA is mixed with prepared cells, slipping into the cells through the temporary holes
3. **Recovery:** Cells are allowed to recover and begin expressing the new genes
4. **Selection:** Cells are grown on kanamycin-containing media, only selecting those that have successfully taken up the plasmid

### Bioreactor Cultivation
Transformed yeast strains would be grown in controlled bioreactor conditions:
- **Temperature:** 28-30°C (optimal for *S. cerevisiae*)
- **pH:** 4.5-6.5 (typical brewing range)
- **Nutrients:** Standard yeast media with appropriate carbon sources
- **Monitoring:** Track vanilla production and fluorescence levels

---

## 7. Beer Production Process

### Fermentation Strategy
The engineered yeast would be used in a somewhat standard brewing process using modified yeast:

1. **Primary Fermentation:** Standard beer brewing with engineered yeast
2. **Vanilla Development:** Vanillin production occurs during fermentation
3. **Quality Control:** Monitor vanilla levels and fluorescent properties
4. **Final Product:** Beer with natural vanilla flavor and UV-reactive properties

### Expected Properties
- **Taste:** Natural vanilla notes from biosynthetic vanillin
- **Appearance:** Normal beer color under standard lighting
- **UV Response:** Blue fluorescence under blacklight
- **Safety:** Food-grade ingredients throughout

---

## 8. Plasmid Synthesis & Implementation

### Professional Synthesis Services
For actual implementation, the designed plasmid would be synthesized by specialized companies:

- **Twist Bioscience:** Custom DNA synthesis
- **Genscript:** Plasmid construction services  
- **Integrated DNA Technologies (IDT):** Oligonucleotide and gene synthesis

I have not yet had this plasmid synthesized, but the design is complete and ready for ordering from any of these providers.

### Quality Control
Professional synthesis includes:
- Sequence verification
- Functional testing
- Sterile preparation
- Documentation packages

---

## 9. Real-World Applications & Considerations

### Regulatory Aspects
- **FDA Approval:**Genetically modified beer yeast is Generally Regarded as Safe (GRAS), however notification can be voluntarily submitted to the FDA for review 
- **Biosafety Assessment:** Ensure no harmful byproducts or allergens are produced by your modifications or process
- **Labeling Requirements:** Clear indication of genetic modification

### Commercial Viability
- **Market Differentiation:** Unique product positioning
- **Cost Analysis:** Comparing to traditional vanilla flavoring
- **Scalability:** Production volume considerations

### Future Improvements
- **Optimization:** Fine-tuning expression levels
- **Additional Flavors:** Expanding to other natural compounds
- **Enhanced Properties:** Additional functional characteristics

---

## 10. Key Resources & Tools

### Essential Databases
- **[Addgene](https://www.addgene.org/):** Plasmid repository and ordering
- **[UniProt](https://www.uniprot.org/):** Protein sequence and function database
- **[NCBI](https://www.ncbi.nlm.nih.gov/):** Genetic sequence databases
- **[KEGG](https://www.genome.jp/kegg/):** Metabolic pathway information

### Software Tools
- **Genome Compiler:** Plasmid design and simulation (shut down in 2020, however archived in this repo on Adobe Air)
- **SnapGene:** Plasmid design and visualization
- **Benchling:** Molecular biology cloud platform
- **ApE (A Plasmid Editor):** Free plasmid design software

### Professional Services
- **Twist Bioscience:** DNA synthesis
- **Genscript:** Molecular cloning services
- **New England Biolabs:** Restriction enzymes and reagents



---

## Conclusion

This project demonstrates the complete workflow for engineering novel properties into brewing yeast, from initial concept to final plasmid design. The main goal of this project is not just to create a functional product, but show how an individual with a background in biology can start their own genetic engineering projects. While today we focused on yeast as the combination of vanilla biosynthesis and fluorescent reporting is easy to showcase in a "beer" context, the same principles and methodologies can be applied to a wide range of organisms and applications, from pharmaceuticals to biofuels, to other modified foods and animals.

The methodology presented here serves as a template for similar bioengineering projects, emphasizing:
- Thorough literature research
- Strategic pathway design
- Systematic plasmid construction
- Practical implementation considerations

This approach bridges fundamental molecular biology with real-world applications, demonstrating how genetic engineering can create innovative solutions and how open source databases and tools empower individuals to bring their ideas to life in the field of genetic engineering.

---



**Project Status:** Design phase complete, ready for synthesis and testing

**Applications:** Craft brewing, biotechnology demonstration, synthetic biology education

**Future Work:** Optimization studies, regulatory approval process, commercial scaling

*This document serves as both a portfolio piece and an educational resource for understanding practical genetic engineering workflows.*

### Further Reading
 - [Whose gene is it anyway - The Thought Emporium](https://github.com/thethoughtemporium/Whose-gene-is-it-anyway)
 - [Intro to Genetic Engineering - The Thought Emporium](https://github.com/thethoughtemporium/Intro-To-Genetic-Engineering)
 - [De novo biosynthesis of vanillin in fission yeast (Schizosaccharomyces pombe) and baker's yeast (Saccharomyces cerevisiae)](https://pubmed.ncbi.nlm.nih.gov/19286778/)