Welcome to the SMILES_curation wiki!

version 1.0 has been released.

Thus far, for all the compounds within CII version 2 it has worked fine except for one:

Direct Blue 36, CAS 28407-37-6, `[Na+].[Na+].[Na+].[Na+].[Cu]1Oc2cc(ccc2N\\N=C\\3C(=O1)c4c(N)cc(cc4C=C3[S]([O-])(=O)=O)[S]([O-])(=O)=O)c5ccc6N\\N=C\\7C(=O[Cu]Oc6c5)c8c(N)cc(cc8C=C7[S]([O-])(=O)=O)[S]([O-])(=O)=O`.

The SMILES was giving errors when I tried to sanitize it. Specifically, the errors were:
<br>
`from rdkit import Chem`<br>
`error_struc = [Na+].[Na+].[Na+].[Na+].[Cu]1Oc2cc(ccc2N\\N=C\\3C(=O1)c4c(N)cc(cc4C=C3[S]([O-])(=O)=O)[S]([O-])(=O)=O)c5ccc6N\\N=C\\7C(=O[Cu]Oc6c5)c8c(N)cc(cc8C=C7[S]([O-])(=O)=O)[S]([O-])(=O)=O`<br>
`Chem.MolFromSmiles(error_struc)`<br>
`RDKit ERROR: [13:08:10] Explicit valence for atom # 16 O, 3, is greater than permitted`<br>

Whereas if I run with the option sanitize=False, it works:<br>
`Chem.MolFromSmiles(error_struc, sanitize=False)`<br>
`<rdkit.Chem.rdchem.Mol object at 0x7fc3890d5cb0>`<br>

I tried appyling some solutions, like removing implicit hydrogens for each atom and correcting valences but it didn't work.
This particular molecule requires further work.

Other errors are miss-classified molecules, like CO as organic when it's an inorganic molecule.
