# StandardiseMolecule()
## Current
1. Clears S Group data from the mol file
2. Kekulise structures
3. Identifies and fixes bad valence (where possible)
4. Fix KO to K+ O- and NaO to Na+ O- (Also add Li+ to this)
5. Standardise NO2 groups to [N+](=O)[O-]
6. Change NH+ Cl- to N and HCl
7. Remove stereo from tartrate to simplify salt matching
8. Fix wiggly bonds on sp3 carbons - sets atoms and bonds marked as unknown stereo to no stereo 
9. Remove explicit hydrogens from molecules (excepting certain atom types)
10. Normalise (straighten) triple bonds and allenes 
11. Standardise sulphoxides to charge separated form (need to take care this is just sulphoxides and not sulphonamides or sulphones)
12. “Fix wiggly bonds” on double bonds – set to crossed bond
13. If formal charge on molecule is not zero then protonate and/or deprotonate to neutralise molecule (accepting that for some examples of compounds with quaternary nitrogens and multiple carboxyl, sulphates, phosphates this might not be possible).
14. Correct amides with N=COH
15. Correct bond angles where possible

## New (implemented)

1. Standardize unknown stereochemistry (Handled by the RDKit Mol file parser)
   1. Fix wiggly bonds on sp3 carbons - sets atoms and bonds marked as unknown stereo to no stereo
   2. Fix wiggly bonds on double bonds – set double bond to crossed bond
2. Clears S Group data from the mol file
3. Kekulize the structure
4. Remove non-chiral H atoms (Hs that don't have wedged bonds to them in the mol block)
5. Normalization:
   1. Fix hypervalent nitro groups 
   2. Fix KO to K+ O- and NaO to Na+ O- (Also add Li+ to this)
   3. Correct amides with N=COH
   4. Standardise sulphoxides to charge separated form
   5. Standardize diazonium N (atom `:2` here: `[*:1]-[N;X2:2]#[N;X1:3]>>[*:1]`) to N+
   6. Ensure quaternary N is charged
   7. Ensure trivalent O (`[*:1]=[O;X2;v3;+0:2]-[#6:3]`) is charged
   8. Ensure trivalent S (`[O:1]=[S;D2;+0:2]-[#6:3]`) is charged 
   9. Ensure halogen with no neighbors (`[F,Cl,Br,I;X0;+0:1]`) is charged
6. If formal charge on molecule is not zero then protonate and/or deprotonate to neutralise molecule (accepting that for some examples of compounds with quaternary nitrogens and multiple carboxyl, sulphates, phosphates this might not be possible).
7. Remove stereo from tartrate to simplify salt matching
8. Normalise (straighten) triple bonds and allenes 
9. ~Add chiral Hs~ This is desirable, but it's very easy to get things wrong and create an incorrect stereoisomer. We won't do it on the first pass.

# GetParentMolecule()
## Current
1. Identify salts or isotopes for processing (currently this is done from the inchi e.g. inchi like '%.%' or inchi like '%/i%’ but can be achieved in other ways).
2. Identify metal containing compounds for which structures are to be excluded from ChEMBL (using a metal list and a set of rules – details to be supplied). For these molecules they do not need to be salt stripped.  However, from these compounds water molecules and isotopes are removed to make a parent so they can be grouped as parents and salts
3. For all other compounds salt stripping is performed to form a parent molecule
4. Salts removed according to the CHEMBL salt list 
5. Solvents are then removed according to the solvents list
6. Isotopes are removed
7. If no salts are removed the molecule is defined as a mixture but isotopes are then removed
8. Check for “empty" salts i.e. both components are salts.  If this is true the salt is recreated but any isotopes or solvent are removed
9. Formal charges before and after salt stripping are checked and parent neutralised if necessary. This will deal with carboxylic acid salts and HCl salts where the molecules are drawn as XNH+ and Cl- rather than XN and HCl
10. Allows the option to add specific compounds that are flagged to be salt stripped even though they fit the criteria for being excluded from the process.  Currently one specific example is ranitidine bismuth citrate (CHEMBL2111286).

## New (proposed)


# CheckMolecule()

## Current
1. Number of atoms <1 i.e. empty CTAB
2. Polymer
3. V3000 mol file
4. 3D coordinates in mol file
5. Illegal bond type
6. Illegal bond stereo
7. Multiple stereobonds on stereoatom
8. Overlapping atoms (atoms with identical coordinates)
9. Zero coordinates (all atoms have zero coordinates) - can happen when mol file created from smiles stereo bond in ring
10. Stereobond in ring
11. Stereobond between stereo centres
12. Crossed bonds in ring
13. Radicals that don’t fit known stable radical patterns (allowed are 'Nitric Oxide, Aminoxyl’)
14. StereoCentersMOL/INCHI/CSMILES mismatch
15. StereoCentersMOL_CSMILES/INCHI mismatch
16. StereoCentersMOL_INCHI/CSMILES mismatch
17. StereoCentersINCHI_CSMILES/MOL mismatch
18. InChI warning:Unknown element(s)
19. InChI warning:Bond to nonexistent atom
20. InChI warning:Multiple bonds between two atoms
21. InChI warning:Atom has more than 3 aromatic bonds
22. InChI warning:Too many atoms
23. InChI warning:Atom X has more than 20 bonds
24. InChI warning:Accepted unusual valence(s)
25. InChI warning:Empty structure
26. InChI warning:All other warnings
27. Illegal input

## New (Implemented)
1. Number of atoms <1 i.e. empty CTAB
2. Polymer
3. V3000 mol file
4. 3D coordinates in mol file
5. 3D flag set on 2D molecule
6. Illegal bond type
7. Illegal bond stereo
8. Multiple stereobonds on stereoatom
9. Overlapping atoms (atoms with identical coordinates)
10. Zero coordinates (all atoms have zero coordinates) - can happen when mol file created from smiles 
11. Stereobond in ring
12. Stereobond between stereo centres
13. Crossed bonds in ring
14. Radicals that don’t fit known stable radical patterns (allowed are 'Nitric Oxide, Aminoxyl’)
15. StereoCenters MOL/InChI/RDKit mismatch
16. StereoCenters MOL_RDKit/InChI mismatch
17. StereoCenters MOL_InChI/RDKit mismatch
18. StereoCenters InChI_RDKit/MOL mismatch
19. InChI warning:Accepted unusual valence(s)
20. InChI warning:Empty structure
21. InChI ambiguous stereo
22. Any other InChI error/warning
23. Illegal input (mol block could not be parsed)

### A note on the StereoCenters counts:
- Mol: number of atoms where a wedged bond starts
- InChI: number of tetrahedral stereocenters
- RDKit: number of atomic stereocenters remaining after calling `Chem.AssignStereochemistry()`
