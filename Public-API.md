# High level functions
All functions are in the `structurepipeline` module

* `checker.check_molblock(Mol block)` -> tuple of `(score, warning)` tuples sorted by decreasing `score`
* `standardizer.standardize_molblock(Mol block)` -> Mol block
* `standardizer.standardize_mol(RDKit mol)` -> RDKit mol
* `standardizer.get_parent_molblock(Mol block)` -> Mol block
* `standardizer.get_parent_mol(RDKit_mol)` -> RDKit mol

