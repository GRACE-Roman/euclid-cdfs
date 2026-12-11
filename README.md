# euclid-cdfs

## Setup

Create the conda environment, fetch eazy's templates and filter curves (used by the xrossfit fit in notebook 10), and register the environment as a Jupyter kernel:

```bash
conda env create -f environment.yml
conda activate euclid-cdfs
python -c "import eazy; eazy.fetch_eazy_photoz()"
python -m ipykernel install --user --name euclid-cdfs
```

With micromamba (or mamba) instead of conda, the first two lines are:

```bash
micromamba create -f environment.yml
micromamba activate euclid-cdfs
```

Then select the `euclid-cdfs` kernel in Jupyter or VS Code.

astroquery is installed from GitHub because the notebooks use its Euclid module (`get_spectrum`, `get_cutout`), which changes faster than astroquery releases.

## Data

On this branch (`irsa-cloud`) the notebooks read Euclid DR1 from [IRSA](https://irsa.ipac.caltech.edu/)'s copy in the AWS S3 bucket `nasa-irsa-euclid-dr1`: the catalogues and 1D spectra as HATS Parquet files with [lsdb](https://docs.lsdb.io/), and the mosaics through IRSA's image search, with cutouts read straight from S3. Access is anonymous and has no row limit. The `main` branch uses the ESA [Euclid archive](https://eas.esac.esa.int/) instead. Results go to `output/`.

Notebook 07 downloads two 3D-HST GOODS-S catalogues from [STScI](https://archive.stsci.edu/prepds/3d-hst/) into `data/` the first time it runs (about 100 MB, not committed to the repo).
