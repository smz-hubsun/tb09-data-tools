# TB09 atomic data tools

These standalone preprocessing utilities prepare matched norm-conserving PBE UPFs and `.upf.tb09` companions for the optional one-center correction in [ABACUS PR #8528](https://github.com/deepmodeling/abacus-develop/pull/8528). The scripts and patch were extracted unchanged from [the original implementation](https://github.com/smz-hubsun/abacus-develop/tree/5337ec9e65e31fdc8e372af667a71259c12977d2/tools/tb09_augmentation). The ABACUS examples already provide or link their input pairs. They require no generator at runtime.

## Check the Python environment

Use Python 3 with NumPy and SciPy. From this directory run

```sh
python3 -m unittest -v test_prepare_dataset
```

These checks cover radial densities, partial waves, kinetic density and quadrature. They do not establish the transferability of a pseudopotential.

## Prepare a scalar pair

Use a separate source tree for ONCVPSP 4.0.1. Set `ONCV_SRC` to its root, apply the export patch and rebuild its scalar executable following the ONCVPSP build instructions.

```sh
patch --dry-run -d "$ONCV_SRC" -p1 < oncvpsp-4.0.1.patch
patch -d "$ONCV_SRC" -p1 < oncvpsp-4.0.1.patch
```

Supply a scalar PBE norm-conserving atom with frozen core, polynomial NLCC (`icmod=1`) and UPF output. For example, with a suitable Si.in and the rebuilt executable

```sh
python3 prepare_dataset.py --oncvpsp /path/to/oncvpsp.x --output-dir atomic Si.in
python3 prepare_sphere_projectors.py atomic/Si.upf dual
```

The patch exports all-electron and pseudo partial waves, the all-electron and model core densities and the all-electron core kinetic density. The Python code constructs the smooth core kinetic density. The first command produces a scalar atomic pair. The second adds the weighted least-squares projection map for `fit` with zero ionic coupling on the added projectors. Use both files from `dual/` together, including the same UPF in the starting PBE step. Changing even the formatting of the UPF can invalidate the fingerprint.

## Optional spin-orbit pair

Use the scalar atomic pair before adding the fit projectors and a matching fully relativistic ONCV output containing its UPF. For example

```sh
python3 prepare_soc.py atomic/Ga.upf Ga_FR.out spinor
```

The script checks the reference inputs and species metadata. It combines scalar reconstruction data with the traceless ionic SOC contribution from the relativistic donor and adds the projection maps. It supports diagonal Kleinman–Bylander D matrices. Validate each generated dataset for the intended material and basis.

## Method background

- [Tran and Blaha (2009)](https://doi.org/10.1103/PhysRevLett.102.226401) introduced the TB-mBJ potential.
- [Hamann (2013)](https://doi.org/10.1103/PhysRevB.88.085117) describes ONCV pseudopotentials.
- [Bartók and Yates (2019)](https://doi.org/10.1103/PhysRevB.99.235103) discuss kinetic-density augmentation for ultrasoft pseudopotentials. This repository uses a distinct norm-conserving construction.
