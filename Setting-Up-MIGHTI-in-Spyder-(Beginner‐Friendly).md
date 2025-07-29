This page walks you through how to set up a clean environment and run MIGHTI in **Spyder** without package conflicts.

 **Recommended:** Do **not** install MIGHTI in your base (root) environment. Use a separate conda environment for clean reproducibility.

---

## Step 1: Open Terminal

**Mac:**  
Go to `Applications → Utilities → Terminal`

**Windows:**  
Open `Anaconda Prompt`

---

## Step 2: Create a Clean Conda Environment

```bash
conda create --name mighti python=3.11
conda activate mighti
```

You can replace `mighti` with another name if you prefer.

---

## Step 3: Navigate to Your MIGHTI Folder and Install

If your MIGHTI folder is in `~/Documents/MIGHTI`, run:

```bash
cd ~/Documents/MIGHTI
pip install -e .
```

This installs MIGHTI in **editable mode** — so any changes you make to the code will take effect immediately.

Then install required packages:

```bash
pip install -r docs/requirements.txt
```

---

## Step 4: Install Spyder Kernels in the Environment

This allows Spyder to communicate with this environment:

```bash
conda install spyder-kernels=2.5
```

(Or use `pip install spyder-kernels==2.5.*`)

---

## Step 5: Point Spyder to the New Environment

1. Open **Spyder**
2. Go to `Preferences → Python Interpreter`
3. Select:  
   **"Use the following Python interpreter"**  
   → Browse to:
   - `/opt/anaconda3/envs/mighti/bin/python` (Mac)
   - `C:\Users\yourname\anaconda3\envs\mighti\python.exe` (Windows)
4. Click **Apply and OK**
5. Restart Spyder

---

## Confirm Setup

In the Spyder console, run:

```python
import sys
print(sys.executable)
```

Expected output (Mac):

```python
/opt/anaconda3/envs/mighti/bin/python
```

---

Let me know if you’d like to include notes for PyCharm or VS Code too!