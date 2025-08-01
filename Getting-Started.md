This guide walks you through setting up a clean environment and running MIGHTI in **Spyder**, **VS Code**, or any IDE of your choice.

**Recommended**: Do **not** install MIGHTI in your base (root) environment.  
Instead, use a dedicated `conda` environment for clean reproducibility.

---

## Step 1: Install Anaconda (if not already installed)

1. Go to the [Anaconda website](https://www.anaconda.com/products/distribution)  
   → Create a free account if needed.

2. Download the **Anaconda Distribution** for your operating system (Windows, macOS, or Linux).

3. Follow installation instructions. This will install:
   - Python
   - Spyder
   - Conda package manager

---

## Step 2: Open a Terminal

**Mac:**  
Go to `Applications → Utilities → Terminal`

**Windows:**  
Open **Anaconda Prompt**

---

## Step 3: Create a Clean Conda Environment

Create a new environment for MIGHTI:

```bash
conda create --name mighti python=3.11
conda activate mighti
```

You can replace `mighti` with any name you prefer.

---

## Step 4: Download and Install MIGHTI

Navigate to where you want to store MIGHTI:

```bash
cd ~/Documents  # Or any other folder
git clone https://github.com/starsimhub/mighti.git
cd mighti
```

Install MIGHTI in **editable mode**:

```bash
pip install -e .
```

Install required dependencies:

```bash
pip install -r docs/requirements.txt
```

> If you want to use calibration or documentation features, `requirements.txt` already includes all necessary packages (e.g., `pytest`, `optuna`, `sphinx`, etc.)

---

## Step 5 (Optional): Enable Spyder Compatibility

If you're using **Spyder**, install the Spyder kernel:

```bash
conda install spyder-kernels=2.5
```

(Or: `pip install spyder-kernels==2.5.*`)

---

## Step 6: Point Spyder to the New Environment

1. Open **Spyder**
2. Go to `Preferences → Python Interpreter`
3. Choose:  
   **"Use the following Python interpreter"**  
   → Navigate to:
   - **Mac**: `/opt/anaconda3/envs/mighti/bin/python`
   - **Windows**: `C:\\Users\\yourname\\anaconda3\\envs\\mighti\\python.exe`
4. Click **Apply and OK**
5. Restart Spyder

---

## Step 7: Confirm Setup

In the Spyder **Console**, run:

```python
import sys
print(sys.executable)
```

You should see the path to your conda environment, e.g.,

```bash
/opt/anaconda3/envs/mighti/bin/python
```

---

## You're Done!

You can now:
- Run `mighti_main.py` simulations
- Use Spyder, VS Code, or Terminal
- Run tests: `pytest`
- Calibrate incidence: `python mighti/calibration/calibration_diseases.py`

---

## Troubleshooting

If you encounter issues:
- Check that the right environment is activated
- Reinstall with `pip install -e .` after any major code update
- Report bugs via GitHub Issues