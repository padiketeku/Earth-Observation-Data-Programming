# ENV527 – Setting up your computing platform

You can work in ENV527 on any of three platforms. The notebooks run the same way on all of them.

| Order | Platform | What you need | When to use it |
| --- | --- | --- | --- |
| 1 | **DEA Sandbox** (Geoscience Australia) | A browser, your CDU email and a mobile phone for SMS login codes | Your main platform |
| 2 | **Google Colab** | A browser and a Google account | Backup if the DEA Sandbox is unavailable |
| 3 | **Your own laptop** | Windows 10/11 or macOS, 8 GB RAM or more, about 10 GB free disk space | Optional offline backup |

## Laptop requirements

Bring a Windows or Mac laptop. The heavy computing runs in the cloud (DEA Sandbox or Colab), so a modest laptop is enough; more power is needed only for the optional own-laptop install.

**Minimum to take the unit (browser-based: DEA Sandbox or Colab)**

| Component | Minimum | Recommended |
| --- | --- | --- |
| Operating system | Windows 11, or a macOS version that still receives browser updates | Up to date |
| Processor | Any 64-bit dual-core from about the last 6–7 years | Quad-core |
| Memory (RAM) | 4 GB | 8 GB |
| Screen | 13-inch, 1366 × 768 | 1920 × 1080, so code and plots fit side by side |
| Browser | Current Chrome, Edge, Firefox or Safari | Chrome or Edge |
| Internet | Stable broadband | A reliable connection for streaming imagery |
| Other | Webcam and microphone (online AT1 supervision and Teams presentations); a mobile phone (DEA Sandbox login codes) | |

**Optional own-laptop install**

| Component | Minimum | Recommended |
| --- | --- | --- |
| Operating system | 64-bit Windows 10/11, or macOS (Intel or Apple Silicon) | Windows 11 or recent macOS |
| Memory (RAM) | 8 GB | 16 GB |
| Free disk space | 10 GB (environment and course data) | 20 GB, on an SSD |
| Permissions | Able to install software for your own user account | |

**Good to know**

- **Windows 10:** Microsoft stopped security updates in October 2025. It still runs the browser platforms, but Windows 11 is the safer choice.
- **iPads and tablets:** Colab and the Sandbox open in a browser, but coding all day without a proper keyboard and screen is hard. A laptop is strongly recommended.
- **Chromebooks:** these work for the DEA Sandbox and Colab, but not for the own-laptop install.
- **Work laptops:** these often block software installs or GitHub, so check before the unit starts.
- **No suitable laptop:** contact the unit coordinator before 8 November to arrange a CDU loan laptop.

---

Whatever you choose, run `00_check_environment.ipynb` before Day 1. If the last cell prints **All checks passed**, you are ready.

---

## Option 1: DEA Sandbox (main platform)

Your unit coordinator registers the class with Geoscience Australia before the unit starts, so you can sign up without individual approval. Details and the sign-up date are announced on Learnline.

1. Go to the DEA Sandbox at <https://app.sandbox.dea.ga.gov.au>.
2. Click **Login or Sign up**, then **Sign up**.
3. Register with your **CDU student email** and your mobile number, and click the link in the verification email.
4. Log in. A code is sent to your phone by SMS **every time you log in**, so bring your phone to every class and to the A1 test.
5. Open a **Terminal** in JupyterLab and copy the course materials into your own folder:

   ```
   git clone https://github.com/padiketeku/Earth-Observation-Data-Programming.git env527
   ```

6. Open `env527/setup/00_check_environment.ipynb` and click **Run → Run All Cells**.

**Rules for the Sandbox**

- Work only in your own `env527` folder. The pre-loaded DEA notebooks update at every startup and can overwrite changes made to them.
- Back up your work to GitHub at the end of every session. Geoscience Australia does not guarantee that files are kept.
- Use the Sandbox only for Earth observation work, and never upload sensitive data.

---

## Option 2: Google Colab (backup)

1. Sign in to Google, then open <https://colab.research.google.com>.
2. Choose **File → Open notebook → GitHub**, paste `padiketeku/Earth-Observation-Data-Programming`, and open `setup/00_check_environment.ipynb`.
3. Click **Runtime → Run all**. The first cells install the libraries Colab lacks (1–2 minutes).
4. Save your own copy with **File → Save a copy in Drive**.

**Rules for Colab**

- Colab resets when it disconnects or sits idle. Run the setup cell again at the start of every session.
- Save outputs to Google Drive and push your code to GitHub as you go, so a disconnect never costs you your work.

---

## Option 3: Your own laptop (optional)

You install this once, during the pre-work. No administrator rights are needed.

### Step 1: Install Miniforge (once)

Miniforge is a free Python installer that uses the conda-forge package library, which handles geospatial libraries reliably.

Download the installer from <https://github.com/conda-forge/miniforge>:

| Your computer | Installer |
| --- | --- |
| Windows | `Miniforge3-Windows-x86_64.exe` |
| Mac with Apple chip (M1–M4) | `Miniforge3-MacOSX-arm64.sh` |
| Older Mac with Intel chip | `Miniforge3-MacOSX-x86_64.sh` |

- **Windows:** run the `.exe`, choose **Just Me**, and keep the defaults. Then open **Miniforge Prompt** from the Start menu.
- **Mac:** open **Terminal** and run (using the file name you downloaded):

  ```
  bash ~/Downloads/Miniforge3-MacOSX-arm64.sh
  ```

  Answer **yes** to the prompts, then close and reopen Terminal.

### Step 2: Create the course environment (once, 5–15 minutes)

Download `environment.yml` from the `setup` folder of the course repo, then run:

```
cd Downloads
mamba env create -f environment.yml
```

### Step 3: Start working (every session)

```
mamba activate env527
jupyter lab
```

JupyterLab opens in your browser. Open `00_check_environment.ipynb` and click **Run → Run All Cells**.

### Common problems

| Problem | Fix |
| --- | --- |
| `mamba: command not found` | Mac: close and reopen Terminal. Windows: use **Miniforge Prompt**, not the ordinary Command Prompt. |
| The environment is broken or half-installed | Run `mamba env remove -n env527`, then repeat Step 2. |
| Your work laptop blocks installs | Use the DEA Sandbox or Colab instead. |
| Downloads fail or are very slow | Try again on CDU Wi-Fi or a faster connection. |

