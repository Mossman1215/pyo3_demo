# dev
toolbox
dnf install python-pip clang

pip install maturin
python -m venv pyo3

pip install maturin_import_hook

# build

maturin develop && python

maturin build
