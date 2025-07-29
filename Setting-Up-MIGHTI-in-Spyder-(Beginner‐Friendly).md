This page walks you through how to set up a clean environment and run MIGHTI in Spyder without package conflicts.

Recommended: Do not install MIGHTI in your base (root) environment. Use a separate environment for clean reproducibility.

---

## Step 1: Open Terminal

On Mac, open:

Applications → Utilities → Terminal

On Windows, use:

Anaconda Prompt

---

## Step 2: Create a Clean Conda Environment

```python
conda create --name mighti python=3.11
conda activate mighti
```

You can replace mighti with another name if you prefer.

---

## Step 3: Navigate to Your MIGHTI Folder and Install

Assuming MIGHTI is located in ~/Documents/MIGHTI:

cd ~/Documents/MIGHTI
pip install -e .

This installs MIGHTI in “editable mode” — any code changes will automatically apply.

Then run the following to install required packages:

pip install -r docs/requirements.txt

---

## Step 4: Install Spyder Kernels in the Environment

This step allows Spyder to connect to this environment:

```python
conda install spyder-kernels=2.5
```

(Or use `pip install spyder-kernels==2.5.*`)

---
## Step 5: Point Spyder to the New Environment
	1.	Open Spyder
	2.	Go to python → Preferences → Python Interpreter
	3.	Select: "Use the following Python interpreter" → Browse to:
`/opt/anaconda3/envs/mighti/bin/python` (Mac)
or
`C:\Users\yourname\anaconda3\envs\mighti\python.exe` (Windows)
	4.	Click Apply and OK
	5.	Restart Spyder

---

## Confirm Setup

In the Spyder Console, run:

```python
import sys
print(sys.executable)
```

Expected output:

```python
/opt/anaconda3/envs/mighti/bin/python
```

