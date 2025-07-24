**Note:** If you encounter any issues during setup, please report them to the development team. Your feedback helps us improve the installation process for future users.

---

## Step-by-Step Guide to Installing MIGHTI (Beginner-Friendly)

---

### Step 1: Install Python and Spyder

1. Go to the [Anaconda website](https://www.anaconda.com/products/distribution).  
   You may need to create a free account to download.

2. Download the **Anaconda Distribution** installer for your operating system (Windows, macOS, or Linux).

3. Follow the installation instructions. Anaconda will install:
   - Python
   - Spyder (a user-friendly Python editor)
   - The `conda` package manager

### Step 2: Open Spyder

1. Launch **Anaconda Navigator** from your Applications or Start Menu.

2. Click **Launch** under the **Spyder** icon.

3. Spyder should open with:
   - A script editor (left panel)
   - A console (bottom right), where you will run commands

### Step 3: Install MIGHTI and Dependencies

In the Spyder **console**, type the following **one line at a time**.

> In Spyder, you might need to prefix each command with `!` to run shell commands.

```python
# Clone the repository
git clone https://github.com/starsimhub/mighti.git

# Change into the directory
cd mighti

# Install MIGHTI in editable mode
pip install -e .

# Install required dependencies
pip install starsim stisim