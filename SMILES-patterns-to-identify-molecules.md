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
List of metals: 

Peptides: the SMILES string of a peptide should include the following pattern:
N[C@@H](R)C(=O)O , where:
N is the amine group
[C@@H] is the alpha carbon
R means the side chain of the amino acid, which is different for each one
C(=O)O is the carboxyl group

Reference: https://www.mdpi.com/1420-3049/22/12/2075/htm

Disconnected molecules: SMILES string contains a dot. This may include different kind of molecules such as salts, organometallic etc…
[OH-].[Cl-].[Cl-].[Cl-].[Cl-].[Cr+3].[Cr+3].CCCCCCCCCCCCCCCCCC([O-])=O']. Tetrachloro-μ-hydroxy (μ-stearato)dichromium, CAS 15242-96-3. Is this an organometallic or a mixture?
[K+].[K+].[O-][Cr](=O)(=O)O[Cr]([O-])(=O)=O . Potassium dichromate, CAS 7778-50-9. Is this a salt, an organometallic compound or a mixture?
[O-]S(=O)(=O)[O-].[O-][Cr](=O)(=O)[O-].[O-][Mo](=O)(=O)[O-].[Pb+2].[Pb+2].[Pb+2]']. Pigment Red 104, CAS 12656-85-8. Is this an organometallic or a mixture?

Salts: SMILES string contains a dot and structure has an ionic bond. But again, there are tricky substances.
[Na+].[Na+].[O-][Sn]([O-])=O. Disodium tin trioxide, CAS 12058-66-1. Is that a salt, an organometallic or a mixture?
[Na+].ClN1C(=O)[N-]C(=O)N(Cl)C1=O. 1,3-Dichloro-1,3,5-triazinetrione, sodium salt, CAS 2893-78-9. This is a salt.
O.O.O.O.O.O.O.O.O.O.O=BOB([O-])OB([O-])OB=O.[Na+].[Na+]. Borax (B4Na2O7.10H2O), CAS 1303-96-4. Is this a salt or a mixture?

Inorganic: SMILES string doesn’t contain carbon element C.
[O--].[O--].[O--].[Sb+3].[Sb+3]. Diantimony trioxide, CAS 1309-64-4. Inorganic or metalloid? Inorganic since there is no bond to a C
[Na+].F[B-](F)(F)F. Sodium tetrafluoroborate, CAS 13755-29-8. this is inorganic, no bond to C atom.

Non-salt: SMILES string is filtered from all those above and doesn’t match the filters.
S. Sulfur, CAS 7704-34-9. Not a salt, nor an organometal, peptide, disconnected molecule. But inorganic.
OB(O)O. Boric acid, CAS 10043-35-3. This is an acid, but still can be considered inorganic as well.
 
References:
https://www.daylight.com/dayhtml/doc/theory/theory.smiles.html
https://www.daylight.com/meetings/summerschool98/course/dave/smiles-convent.html

