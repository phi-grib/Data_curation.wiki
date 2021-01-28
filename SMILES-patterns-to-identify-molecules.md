**Organic compounds:**<br>
Organic compounds are defined as compounds where its SMILES includes at least a carbon atom bond to either an hydrogen or a halogen atom (F,I,Cl,Br). If those conditions are not given, then a compound will be considered as inorganic.<br>
Pattern to check carbon atom presence:<br> 
* `C[^saeroudnfl]`: checks for a C (upper case) not followed by the letters present within the square brackets.
* `[^SATM]c`: checks for a c (lower case) not preceded by the letters present within the square brackets.
* `\(\[H\]\).?[Cc]`: checks for hydrogen presence preceding either a C or a c
* `\[H\].?[Cc]`: same as above, but without parenthesis
* `[Cc]\(\[H\]\)`: checks for hydrogen presence following either a C or a c
* `['Cl','Br']`: checks if any of those elements (chlorine, bromine) in the list are present in the SMILES string
* `I[^rn]`: checks for an I (iodine) not followed by the letters within the brackets
* `F[^rem]`: checks for an F (fluorine) not followed by the letters within the brackets

It is important to mention that for the hydrogen check, the function Chem.AddHs from rdkit is used in order to generate those hydrogens.

**Organometallic:**<br> 
Organometallic compounds are those that have a metal atom bound to an organic molecule, either directly or as a coordination compound.
The algorithm here checks for the presence of those elements, which usually appear between brackets [] in the SMILES string, from a list of metal atoms and its ions. If a metal is identified, then the compound is considered as an organometallic.<br>
List of metals: `['[Al]','[Sc]','[Ti]','[V]','[Cr]','[Mn]','[Fe]','[Co]','[Ni]','[Cu]','[Zn]','[Y]','[Zr]','[Nb]','[Mo]','[Tc]','[Ru]','[Rh]','[Pd]','[Pd++]','[Ag]','[Cd]','[Cd++]','[Hf]','[Ta]','[W]','[Re]','[Os]','[Ir]','[Pt]','[Au]','[Sn]','[Pb]','[Hg]','[Cd+2]','[Cr+3]','[Cr+6]','[Sn+3]', '[Mg++]','[Sb+3]','[Al+3]','[Ba++]','[Fe+3]','[Mg+2]','[B+3]','[B]','[Pb++]', '[Zr-2]','[Mn+2]','[Mn+3]','[Sb]','[Ti+4]','[Fe++]','[Pd++]','[Rb+]','[Mg]','[Ca++]','[As]','[Si]','[Ge]','[Te]','[Bi]']`

**Peptides:**<br> 
the SMILES string of a peptide should include the following pattern:<br>
* `N\[C@@H\].+C\(=O\)O` or `N\[C@H\].+C\(=O\)O` where:
    * N is the amine group
    * [C@@H] is the alpha carbon for L-aminoacids
    * [C@H\] is the alpha carbon for D-aminoacids
    * .+ is for the side chain of the amino acid, which is different for each one (. stands for any symbol and + for one or more times)
    * C(=O)O is the carboxyl group

**Salts:**<br> 
Salts will be divided in either organic or inorganic, depending if it contain carbon atoms according to the rules above or not.
To check wether a molecule is a salt or not, Chem.SaltRemover from RDKit will be used. It basically "disconnects" the substance and returns the main compound with the split ion. The code checks if there's indeed a split ion and returns True. If not, doesn't consider the substance as a salt. It looks for the ions that are stored in the documents salts.txt in RDKit source code, but one can implement its own ions if that's the case.

**Inorganic:**<br>
Basically, every substance that doesn't apply for the rules of organic is considered inorganic. Then it's checked if it's a salt or an inorganic metal, and if not, the inorganic tag is left to describe the type of structure. Future work must be done in this aspect, specially regarding mixtures or other compounds that should be tagged as inorganic salt but they're not because their SMILES don't contain a dot (.) indicating disconnected structure.

**Inorganic metal:**<br>
When the substance has been tagged as inorganic, this checks if indeed it's a metal by looking at the list above. If the substance is present in the list, then it's considered an inorganic metal
 
Main references:
* SMILES theory:
    * https://www.daylight.com/dayhtml/doc/theory/theory.smiles.html
    * https://www.daylight.com/meetings/summerschool98/course/dave/smiles-convent.html
* Peptide pattern in SMILES:
    * https://www.mdpi.com/1420-3049/22/12/2075/html
* Salt Remover from RDKit:
    * http://rdkit.org/docs/source/rdkit.Chem.SaltRemover.html
* Theoretical background of the workflow:
    * Gadaleta, D et al. 2019: [A new semi-automated workflow for chemical data retrieval and quality checking for modeling applications](https://jcheminf.biomedcentral.com/articles/10.1186/s13321-018-0315-6) 
    * Bento, AP et al. 2020: [An open source chemical structure curation pipeline using RDKit](https://jcheminf.biomedcentral.com/articles/10.1186/s13321-020-00456-1)