# ComfyUI Tutorial (Beginner's Detailed Version)

## General Catalogue

- [ComfyUI Tutorial (Beginner's Detailed Version)](#comfyui-tutorial-beginners-detailed-version)
  - [General Catalogue](#general-catalogue)
  - [Table directory](#table-directory)
  - [Guide](#guide)
  - [How to read this article](#how-to-read-this-article)
- [Part I: Installation and Initial Operation](#part-i-installation-and-initial-operation)
  - [1.1 Operating Mode and Hardware Threshold](#11-operating-mode-and-hardware-threshold)
  - [1.2 Comfy Desktop Installation](#12-comfy-desktop-installation)
  - [1.3 Windows Portable Edition and Manual Installation](#13-windows-portable-edition-and-manual-installation)
  - [1.4 Directory Structure and Model Placement](#14-directory-structure-and-model-placement)
  - [1.5 The first text-to-image workflow](#15-the-first-text-to-image-workflow)
  - [1.6 Save, export and reuse workflows](#16-save-export-and-reuse-workflows)
- [Part II: Interface and Core Mechanism](#part-ii-interface-and-core-mechanism)
  - [2.1 Interface Partitioning](#21-interface-partitioning)
  - [2.2 Node Anatomy and Data Types](#22-node-anatomy-and-data-types)
  - [2.3 Add nodes, connections and shortcut keys](#23-add-nodes-connections-and-shortcut-keys)
  - [2.4 Execution Model: Topological Sorting, Caching and Partial Execution](#24-execution-model-topological-sorting-caching-and-partial-execution)
  - [2.5 Verification, Error Status and Issue Panel](#25-verification-error-status-and-issue-panel)
- [Part III: Model Ecology and Loading Methods](#part-iii-model-ecology-and-loading-methods)
  - [3.1 Integrated Weights and Separated Weights](#31-integrated-weights-and-separated-weights)
  - [3.2 File Format and Numerical Accuracy](#32-file-format-and-numerical-accuracy)
  - [3.3 Prompt Word Encoding and Weight Grammar](#33-prompt-word-encoding-and-weight-grammar)
  - [3.4 LoRA and style overlay](#34-lora-and-style-overlay)
  - [3.5 VAE and Decoding Quality](#35-vae-and-decoding-quality)
- [Part IV: Sampling and Image Quality Control](#part-iv-sampling-and-image-quality-control)
  - [4.1 Latent Space and Diffusion Links](#41-latent-space-and-diffusion-links)
  - [4.2 KSampler Parameter Full Solution](#42-ksampler-parameter-full-solution)
  - [4.3 Selection of Samplers and Schedulers](#43-selection-of-samplers-and-schedulers)
  - [4.4 Resolution, aspect Ratio and batch size](#44-resolution-aspect-ratio-and-batch-size)
  - [4.5 K Sampler Advanced: Segmented control](#45-k-sampler-advanced-segmented-control)
- [Part V: Practical Workflow Formula](#part-v-practical-workflow-formula)
  - [5.1 Adjust the text-to-image skeleton by model family](#51-adjust-the-text-to-image-skeleton-by-model-family)
  - [5.2 Raw Image (Img2Img)](#52-raw-image-img2img)
  - [5.3 Partial Repainting (Inpaint)](#53-partial-repainting-inpaint)
  - [5.4 High-definition Restoration and Magnification](#54-high-definition-restoration-and-magnification)
  - [5.5 ControlNet Structure Guidance](#55-controlnet-structure-guidance)
  - [5.6 Regional Composition and Condition Combination](#56-regional-composition-and-condition-combination)
  - [5.7 Batch Generation and Queues](#57-batch-generation-and-queues)
  - [5.8 Video, audio, 3D and API nodes](#58-video-audio-3d-and-api-nodes)
- [Article 6: Expansion, Automation and Collaboration](#article-6-expansion-automation-and-collaboration)
  - [6.1 ComfyUI Manager](#61-comfyui-manager)
  - [6.2 Installation Boundaries and Security of Custom Nodes](#62-installation-boundaries-and-security-of-custom-nodes)
  - [6.3 Subgraphs, Grouping and Application Modes](#63-subgraphs-grouping-and-application-modes)
  - [6.4 Workflow JSON, API Format and Local Script Invocation](#64-workflow-json-api-format-and-local-script-invocation)
  - [6.5 Local Priority and Offline Practices](#65-local-priority-and-offline-practices)
- [Article 7 Performance Tuning and Troubleshooting](#article-7-performance-tuning-and-troubleshooting)
  - [7.1 Video Memory Budget and Loading Strategy](#71-video-memory-budget-and-loading-strategy)
  - [7.2 Quick Check of Startup Parameters](#72-quick-check-of-startup-parameters)
  - [7.3 Common Error Diagnosis Matrix](#73-common-error-diagnosis-matrix)
  - [7.4 Systematic investigation process](#74-systematic-investigation-process)
  - [7.5 Performance Measurement Methods](#75-performance-measurement-methods)
- [Appendix A Terminology, Misconceptions and Exercises](#appendix-a-terminology-misconceptions-and-exercises)
  - [A.1 Terminology Comparison](#a1-terminology-comparison)
  - [A.2 Common Misunderstandings](#a2-common-misunderstandings)
  - [A.3 Study Checklist](#a3-study-checklist)
  - [A.4 Self-test questions](#a4-self-test-questions)
- [Appendix L Version Context and Reference Materials](#appendix-l-version-context-and-reference-materials)
  - [L.1 Evolution of Capabilities and Forms](#l1-evolution-of-capabilities-and-forms)
  - [1.2 Official Documentation Index](#12-official-documentation-index)
  - [References](#references)

## Table Directory

- Table 0-1 Three Operating Modes of ComfyUI
- Table 1-1 Hardware Configuration and Available Model Grades (Empirical Reference)
- Table 1-2 `ComfyUI/models/` Common subdirectories and corresponding nodes
- Table 1-3 Nodes and Responsibilities of the Minimum Text-to-Image Workflow
- Table 2-1 ComfyUI Workspace Partitioning
- Table 2-2 Colors and Meanings of Core Data Types
- Table 2-3 Commonly Used Shortcut Keys
- Table 3-1 Common Model Families and Loading Methods
- Table 3-2 Common Weight Precision and Trade-offs
- Table 4-1 `KSampler` Parameters and adjustable aperture
- Table 4-2 Characteristics and Applicable Scenarios of Common Samplers
- Table 4-3 Common Aspect Ratios and Pixel Sizes (Multiples of 8)
- Table 5-1 Comparison of Two Magnification Routes
- Table 6-1 Dependency installation commands corresponding to the three installation forms
- Table 6-2 Commonly Used Local HTTP and WebSocket Interfaces
- Table 7-1 Sequence of Handling when Video Memory is Insufficient
- Table 7-2 High-frequency Startup Parameters
- Table 7-3 Symptoms, Root Causes and First-Round Repair
- Table A-1 Comparison of Core Terms
- Table L-1 Key Capability Context of ComfyUI
- Table 1-2 Official Information Entry

## Guide

ComfyUI is an open-source node-based interface and inference engine for visual generation. The generation process of images, videos, audios and 3D content is split into several nodes, and models, text conditions, latent variables, pixel images and masks are passed between the nodes through typed connections. The entire image is saved in JSON form. Workflow is both a runnable program and a reproducible and shareable record of experiments.

Unlike the interface that concentrates all parameters on a single page of form, ComfyUI explicitly places each step on the canvas: which model to load, how to encode the prompt words, from which step to start sampling, and whether to amplify after decoding are all determined by the connection lines. The cost is that when you first get started, you need to understand the data flow. The benefit is that the same set of skeletons can directly replace the model, be inserted into ControlNet, or be partially redrawn without having to rebuild the entire process.

ComfyUI adopts a client-server architecture. The Python server is responsible for model loading, video memory management, and diffusion computing. The front end in the browser is responsible for canvas editing and task submission. When deployed locally, data and models remain on the user's own disk, and by default, no generated content is sent to external services.

**Table 0-1 Three Operating Modes of ComfyUI**

| "Form" | Operating location | Installation cost | Environmental control | Offline capability | Applicable circumstances |
|------|----------|----------|----------|----------|----------|
| ComfyUI Open Source Version (Manual/Portable) | Local GPU | Python, Git and their dependencies need to be configured, or the portable package needs to be decompressed | Fully self-controlled, with fixed versions and dependencies | Full support | Long-term local creation, customized nodes, and batch automation |
| Comfy Desktop | The local GPU can also be switched to the cloud | Install an application to automatically configure the operating environment internally | Manage multiple builds and snapshots by the application | Local build support | I hope to minimize the hassle to the environment and have multiple versions coexist |
| Comfy Cloud | Host NVIDIA Gpus | No installation required. Open the browser | Platform hosting, standard building and custom building | Internet connection required | The video memory of this machine is insufficient. I'm temporarily trying out a template |

The three forms share the same canvas, nodes and JSON workflow. The workflows in the template library can be migrated between the local and cloud environments. When migrating, it is necessary to ensure that the corresponding models and custom nodes are available.

The terms of this tutorial: The interface menu shall be based on the original English name and accompanied by Chinese explanations. The command can be executed in both Bash and PowerShell, and is used in the Windows portable version `python_embeded\python.exe` Substitution `python`; The node names should be in their original English names to avoid ambiguity caused by different Chinese versions. Features involving specific version changes are all marked with version prerequisites.

## How to read this article

The first article addresses the issue of "installation and operation", covering hardware judgment, three installation paths, directory specifications, and the first text-to-image workflow. The second part explains the interface and execution mechanism to provide a basis for troubleshooting. The third to fifth articles focus on models, sampling, and specific task formulas, and can be directly jumped to by task. Article 6: Handling Custom Nodes and API Automation. The seventh article focuses on listing the video memory, parameters and fault matrix. The appendix provides a glossary, common misunderstandings, self-test questions and an index of official materials.

It is only necessary to read 1.1, 1.4, 1.5 and 4.2 when generating the first image. When stable output and batch reuse are needed, read the second, third, fifth, sixth and seventh chapters again.

---

# Part I: Installation and Initial Operation

## 1.1 Operating Mode and Hardware Threshold

The computing power consumption of ComfyUI is concentrated in the forward inference of the diffusion model and the decoding of VAE. The capacity of video memory determines "whether the model and latent variables can be accommodated", while the bandwidth of video memory and computing power determine "how many steps can be taken per second". Model weights can be dynamically offloaded between video memory and in-memory during runtime, so small video memory is not completely unavailable, but an increase in the number of offloads will significantly prolong the generation time.

**Table 1-1 Hardware Configuration and Available Model Grades (Empirical Reference)**

| Video memory | Feasible gear | Typical resolution | Key measures |
|------|----------|------------|----------|
| 4–6 GB | SD 1.5 Full precision/SDXL quantization or low memory mode | From 512×512 to 768×768 | Dynamic video memory and asynchronous offloading `--lowvram`, `--cpu-vae` Block VAE |
| 8–10 GB | SD 1.5 batch, SDXL, and some 6B-12B FP8 models | From 768×768 to 1024×1024 | Control `batch_size` Separate loading to avoid mounting multiple ControlNets simultaneously |
| 12–16 GB | SDXL high-resolution, FLUX class 12B FP8, lightweight video model | 1024×1024 and above | Enhanced sampling and secondary amplification can be used, leaving an appropriate 1 to 2 GB of video memory margin |
| 24GB and above | 20B-level models, long videos, and multi-model series connection | 1536×1536 and above | Can be enabled `--highvram` Reduce repetitive loading |

In terms of the graphics card backend: NVIDIA uses CUDA, which has the most complete ecosystem and operator coverage. AMD is used on Linux through ROCm and on Windows through the corresponding PyTorch package. Intel Arc and Core Ultra with Arc graphics cards use XPU. Apple Silicon through MPS. When installing PyTorch, it must be matched with the backend. The CUDA version of wheel cannot be installed on the Intel platform.

Sufficient space should be reserved for the system disk and model disk. The weight of a single large model is often several gigabytes. It is common for the weight of combined models, LoRA, magnified models and video models to reach tens or even hundreds of gigabytes.

## 1.2 Comfy Desktop Installation

Comfy Desktop integrates the ComfyUI mainline, Python environment, Comfyui-Manager and dependencies into one application, making it suitable for users who are new to it or need multiple versions to coexist.

1. Download the installation package corresponding to Windows, macOS or Linux from the official channel and complete the installation.
2. When starting up for the first time, the Settings interface will ask about the local build and Comfy Cloud. Select local build, and download and install the ComfyUI runtime environment from the Settings interface. I only plan to skip this step when using the cloud.
3. After entering the homepage, you can go to **Builds ** View the installed builds in the middle. Each build has an independent version, directory and startup parameters.
4. It's in the top capsule menu **Storage ** The page can be set with a shared model directory, and multiple builds can share the same batch of weights to avoid duplicate downloads.
5. Before updating the build, the application will first create a snapshot. When problems occur in the new version, they can be rolled back through snapshots.

The desktop version comes with ComfyUI-Manager by default. Installing custom nodes does not require additional cloning of the Manager repository. The log and configuration directory for the desktop version on Windows is `C:\Users\<User name>\AppData\Roaming\ComfyUI\logs` At the same level `ComfyUI` Folder Corresponding to macOS `~/Library/Application Support/ComfyUI`.

## 1.3 Windows Portable Edition and Manual Installation

Manual installation is suitable for scenarios where precise control over Python versions, dependencies, and startup parameters is required. The official process is divided into four steps: creating an independent virtual environment, cloning the repository, installing backend dependencies and ComfyUI dependencies, and starting the service.

**Step 1: Create a virtual environment**

```bash
conda create -n comfyenv python=3.12
conda activate comfyenv
```

Either Miniconda or venv can be used, with the aim of preventing ComfyUI from relying on and polluting the system Python.

**Step 2: Clone the code repository**

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
cd ComfyUI
```

If Microsoft Visual C++ Redistributable is missing in Windows, the latest runtime library needs to be installed first.

**Step 3: Install PyTorch that matches the graphics card**

Install the CUDA version of NVIDIA graphics cards through the official current stable channels:

```bash
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130
```

AMD Linux uses the ROCm channel, Intel Arc uses the XPU channel, and Apple Silicon can use the PyTorch nightly channel

```bash
# AMD Linux
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm7.2

# Intel Arc / XPU
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/xpu
```

After installation, verify whether the backend is recognized

```bash
python -c "import torch; print(torch.cuda.is_available(), torch.version.cuda)"
# Intel The platform has been changed topython -c "import torch; print(torch.xpu.is_available())"
```

**Step 4: Install the ComfyUI dependency and start it**

```bash
pip install -r requirements.txt
python main.py
```

Terminal display `Starting server` And the local address `http://127.0.0.1:8188` It has been successfully started. You can view the canvas by opening this address in your browser. Press to stop the service in the terminal `Ctrl+C`.

The Windows Portable version packages Python and its dependencies together `ComfyUI_windows_portable` Double-click in the middle `run_nvidia_gpu.bat` It can be started immediately without the need to install Python or Git separately. When installing plugin dependencies for the portable version, the built-in ones must be used `python_embeded\python.exe` The system cannot be directly invoked `python`:

```bash
python_embeded\python.exe -m pip install -r ComfyUI\custom_nodes\<Node directory>\requirements.txt
```

**Update the manual installation version**

```bash
cd ComfyUI
git pull
pip install -r requirements.txt
```

It is recommended to record the current commit before updating.`git rev-parse HEAD` So as to fall back when there is a dependency conflict.

## 1.4 Directory Structure and Model Placement

The program body and model weights are stored separately. The model file will not be included in the installation package. You need to obtain it yourself and place it in the corresponding subdirectory.

**Table 1-2 `ComfyUI/models/` Common subdirectories and corresponding nodes**

| Subdirectory | Stored content | Typical loading node |
|--------|----------|--------------|
| `checkpoints` | Integrated diffusion model weights, including UNet/DiT, text encoder and VAE | `Load Checkpoint` |
| `diffusion_models `(Old Version` unet`) | Separated diffusion backbone weight | `UNETLoader `/` Load Diffusion Model` |
| `clip` | Text encoder weights, such as CLIP-L, CLIP-G, T5-XXL | `CLIPLoader `/` DualCLIPLoader `/` TripleCLIPLoader` |
| `clip_vision` | Visual encoder, for use by IP-Adapter, etc | `Load CLIP Vision` |
| `vae` | Image codec | `VAELoader` |
| `loras` | Fine-tune the weights with LoRA | `LoraLoader` |
| `controlnet` | ControlNet conditional guidance weights | `ControlNetLoader` |
| `upscale_models` | Super-resolution models such as ESRGAN and SwinIR | `UpscaleModelLoader` |
| `embeddings` | Textual Inversion embedding | The prompt words are referenced by file name |
| `style_models` | Style transfer model | `StyleModelLoader` |

In addition, the root directory also has `custom_nodes`(Custom Node)` input ` (` Load Image `(Read input graph)` output ` (` Save Image `The result written` temp `with` user `. After copying the file to the model directory, press on the canvas` R`Refresh the list of nodes and models; Restart ComfyUI when it is still not visible.

When multiple ComfyUI instances or sharing the model with other interfaces, the root directory can be copied `extra_model_paths.yaml.example` for `extra_model_paths.yaml` Write additional search paths:

```yaml
shared_models:
    base_path: D:\AI\Models
    checkpoints: checkpoints
    loras: loras
    vae: vae
    controlnet: controlnet
    diffusion_models: diffusion_models
    upscale_models: upscale_models
```

Comfy Desktop is in the capsule menu **Storage ** The page adds a shared model directory, and the configuration file is located `C:\Users\<User name>\AppData\Roaming\ComfyUI\extra_models_config.yaml` Back up before making any modifications. After saving, a restart is required for it to take effect.

## 1.5 The first text-to-image workflow

This section builds the minimum text-to-image link of SD 1.5 from a blank canvas, with a total of 7 nodes and 9 connections. Download first `v1-5-pruned-emaonly-fp16.safetensors` Put in `ComfyUI/models/checkpoints`.

**Table 1-3 Nodes and Responsibilities of the Minimum Text-to-Image Workflow**

| Node | The category it belongs to | Duties |
|------|----------|------|
| `Load Checkpoint` | `model > loaders` | Load the weights and output `MODEL`, ` CLIP `, ` VAE`"Three Roads |
| `CLIP Text Encode (Prompt)` ×2 | `model > conditioning` | Encode the positive and negative prompt words as `CONDITIONING` |
| `Empty Latent Image` | `model > latent` | Generate blank latent variables of the specified size |
| `KSampler` | `model > sampling` | Perform denoising sampling in the latent space |
| `VAE Decode` | `model > latent` | Restore latent variables to pixel images |
| `Save Image` | `image` | Preview and save the PNG |

The construction sequence is as follows:

1. Click on the ComfyUI logo in the upper left corner **Menu **) → ** New **Open the blank canvas.
2. Right-click on the blank area →**Add Node ** → `model ` → ` loaders ` → ` Load Checkpoint `In` ckpt_name`Select the SD 1.5 weights that have been placed in the drop-down box.
3. According to the `N` Open the node library and search `KSampler` And click on the canvas place; the `Load Checkpoint` the `MODEL` Connect to `KSampler` the `model`.
4. Add two `CLIP Text Encode (Prompt)` Fill in positively `beautiful scenery nature glass bottle landscape, purple galaxy bottle` Fill in negatively `text, watermark`. the ` Load Checkpoint`the ` CLIP`Connected to two text encoding nodes simultaneously ` clip`; Then, take the positive node ` CONDITIONING`Connect to ` KSampler`the ` positive`Negative connection ` negative`.
5. "Add `Empty Latent Image` Suppose `width = 512`, ` height = 512 `, ` batch_size = 1 `"` LATENT `Connect to` KSampler `the` latent_image`.
6. "Add `VAE Decode`"` KSampler `the` LATENT `Connect to` samples `"` Load Checkpoint `the` VAE `Connect to` vae`.
7. from `VAE Decode` the `IMAGE` Drag the output to a blank canvas to release it, and select it in the search box `Save Image` The connection is automatically established.
8. Press when no node is selected `.` Zoom to the full image to be visible; Click **Run ** Or press `Ctrl+Enter`(macOS is ` Cmd+Enter`Submit the task.

After the operation is completed, the image appears in `Save Image` In the node, write simultaneously `ComfyUI/output/ComfyUI_00001_.png`. On the left **Assets **→** Generated **You can view the historical output. If prompted ` KSampler is missing a required input: latent_image`Just fill in the corresponding connections as prompted.

**Connection rules** Three points need to be remembered: One output can be connected to multiple inputs; One input only accepts one connection, and the new connection will replace the old one. Only ports with the same color (the same data type) can be connected.

## 1.6 Save, export and reuse workflows

There are three ways to persist workflows.

- Save JSON: Menu **File **→** Save **(or ** Save As **Obtain independent workflow files, which are suitable for version management and team sharing.
- Output graph embedded: by `Save Image` The PNG written by default writes the workflow that generated it into the metadata. Drag this PNG back to the canvas to restore the entire image.
- Export workflow images: Select from the workflow TAB menu **Export (Workflow Image) ** Generate a screenshot of the PNG canvas with an embedded workflow for easy direct reading and circulation. This function requires ComfyUI frontend 1.61.4 or a newer version.

When opening a workflow shared by others, on the right panel **Issues ** The label will be listed **Missing Nodes ** with **Missing Models **. The missing rows of the model display the target directory, with partial row bands ** Download **Button; The lack of custom nodes can be handled by ComfyUI-Manager ** Install Missing Custom Nodes **"Handle. The two main reasons for the failure of reusing workflows are incorrect download directories or the installation of mismatched custom nodes.

---

# Part II: Interface and Core Mechanism

## 2.1 Interface Partitioning

**Table 2-1 ComfyUI Workspace Partitioning**

| "Region | Location | Main uses |
|------|------|----------|
| Left sidebar | The leftmost vertical bar | Comfy menu, Assets, Node Library, Model Library, Workflows, Apps. After enabling QPOV2, there is also Job History |
| Canvas | Central | Place nodes, connections, groups and subgraphs |
| "Run bar | Floating at the top of the canvas | Batch count, Run, queue mode, cancellation, number of active tasks |
| Right panel | The top bar switch calls out | Currently selected item parameters, node documents (Info), Settings, errors and Issues (Issues) |
| Top bar | Above | Workflow tags, Open and Run controls, account entry |
| Bottom area | Lower left and lower right | Help center, logs/shortcuts/Terminal, as well as panning, mini-map, zooming, and adaptation canvas |

Language switching is located **Settings ** → `Comfy ` → ` Locale`Supports Chinese, English, Russian, French, Japanese and Korean. Menu and node names are commonly in English in community tutorials. Mastering the original English names is helpful for retrieving information.

The queue mode in the run bar provides three levels: **Run ** Submit only when clicked; **Run (On Change) ** Automatically resubmit after the workflow is modified; **Run (Instant) ** Run again immediately after the current task is completed. Used in the debugging stage **Run ** When exploring parameters in batches, you can switch to the last two Settings. Press and hold `Shift` Click **Run ** The task will be inserted to the front of the queue. **Cancel ** Stop the ongoing task.

## 2.2 Node Anatomy and Data Types

Each node consists of four parts: the left input port (input point), the right output port (output point), the internal controls of the node (Widgets, such as text boxes, numeric boxes, drop-down menus), and the title bar. The port color represents the data type, and connections can only be established between ports of the same color.

**Table 2-2 Colors and Meanings of Core Data Types**

| Data type | Port color | Meaning |
|----------|----------|------|
| `MODEL` | Light purple | The backbone of the diffusion model |
| `CLIP` | yellow | Text encoder |
| `VAE` | Rose red | Image latent space codec |
| `CONDITIONING` | orange | The encoded conditions (prompt words, regions, ControlNet injection results) |
| `LATENT` | powder | Latent space tensor |
| `IMAGE` | blue | Pixel image batch |
| `MASK` | green | Grayscale mask, with values ranging from 0 to 1 |
| `INT `/` FLOAT` | grey | Numerical value |
| `MESH` | Bright green | Three-dimensional mesh (commonly seen in three-dimensional custom nodes) |

Some controls support conversion to input ports: Drag the connection line onto the control, and the control becomes an input capable of receiving external data, suitable for parameter scanning or dynamic calculation of steps, seeds, etc. by other nodes.

## 2.3 Add nodes, connections and shortcut keys

There are three ways to add nodes: right-click on the canvas →**Add Node ** Select the classification step by step; According to the `N` Open the node library search; Drag from an existing output port to a blank area to release, directly creating and connecting a compatible node. Hold down when releasing `Shift` A context menu will pop up instead of a search box, which can be found at **Settings → Lite Graph → Link Release ** Adjust the default behavior in the middle.

Right-click to connect.**Hide Link **(Hide the lines but retain the connections) ** Delete **, ** Add Reroute **(Add winding points) or ** Add Node **. The canvas toolbar can hide all lines with one click, and you can also render the lines as curves, right angles or straight lines in the Settings.

**Table 2-3 Commonly Used Shortcut Keys**

| Shortcut key | Function |
|--------|------|
| `Ctrl+Enter `/` Cmd+Enter` | Submit workflow |
| `N` | Open the node library |
| `R` | Re-scan the model and node directories |
| `.` | Zoom to make all nodes visible |
| `Ctrl+C `/` Ctrl+V` | Copy/paste the selected node |
| `Ctrl+Z `/` Ctrl+Y` | Undo/Redo |
| `Shift+ Drag` | Select multiple nodes |
| Drag/with the middle key `"Space+ Drag"` | Pan the canvas |
| Roller | Zoom the canvas |

The shortcut keys may be adjusted according to the front-end version, as shown in the bottom panel **Shortcuts ** The page is the standard.

## 2.4 Execution Model: Topological Sorting, Caching and Partial Execution

The ComfyUI server executes the workflow as a directed acyclic graph. After submission, verification is performed first, and then topological sorting is carried out based on dependency relationships: it will only be executed when all the necessary inputs of a certain node are ready. When an output is connected to multiple downstream links, the result is calculated only once and reused.

**Partial Execution** It is the core source of efficiency for ComfyUI. The server compares the input and parameter cache of each node. Nodes that have not changed directly reuse the last result. When modifying negative prompt words, only the corresponding ones should be used `CLIP Text Encode` And its downstream `KSampler`, ` VAE Decode `Recalculation` Load Checkpoint `with` Empty Latent Image `Keep the cache. When fixing the seed, make changes` Save Image`The previous processing chain can still quickly reproduce the intermediate results.

Cache behavior is affected by startup parameters:`--cache-none ` Disabling multiplexing and recalculating the entire graph each time is suitable for eliminating cache interference.`--cache-lru N ` Limit the number of cache nodes;`--cache-classic ` Use an earlier aggressive caching strategy; The default RAM pressure cache is reclaimed based on memory pressure. When debugging, if you suspect that "the parameters have been changed but the output graph remains unchanged", first check whether the seed is fixed and whether the upstream has mistakenly hit the cache, and then consider it`--cache-none` Restart verification.

**Group ** For visual classification **Subgraph ** Folding a group of nodes into reusable subgraph nodes is suitable for packaging "loading model + encoding prompt words" or "magnification and sharpening" into independent modules. Both do not change the execution semantics but only improve readability and reusability.

## 2.5 Verification, Error Status and Issue Panel

There are four common states for nodes: normal, in execution, faulty, and missing. The error nodes are marked in red. Click on the task pop-up window **Show report ** Or on the right **Issues ** View the complete error report on the panel. The missing status is mostly caused by the core node being renamed after the version upgrade or the workflow referencing an uninstalled custom node.

It is recommended to fix the troubleshooting sequence as follows: Read the node name and input name in the error report → Check if the required input is connected → Check if the model file is located in the corresponding directory → Check if the custom node is installed and the dependencies are complete → Cross-verify with the default workflow to see if it is a core fault.

---

# Part III: Model Ecology and Loading Methods

## 3.1 Integrated Weights and Separated Weights

Early Stable Diffusion 1.5 / SDXL often packaged the diffusion backbone, text encoder and VAE into a single checkpoint, by `Load Checkpoint` Take it out at one time `MODEL`, ` CLIP `, ` VAE `. FLUX, SD3 and many new models are larger in size and commonly use separate files: Diffusion trunk file` models/diffusion_models `Text encoder amplifier` models/clip `VAE release` models/vae `And then by` UNETLoader `, ` CLIPLoader `/` DualCLIPLoader `/` TripleCLIPLoader `with` VAELoader`Load them separately.

The advantage of the split type is that the same set of text encoders can be combined with multiple trunks, and there is no need to repeatedly download large-sized encoders when changing models. The cost is that there are more steps to build images, and incorrect file combinations are more likely to cause a hidden decline in quality.

**Table 3-1 Common Model Families and Loading Methods**

| Model family | Common loading combinations | Text encoder | Remarks |
|----------|--------------|------------|------|
| SD 1.5 | `Load Checkpoint` | CLIP-L | The 512×512 benchmark has a low demand for video memory |
| SDXL | `Load Checkpoint` Or separated type | CLIP-L + CLIP-G (dual encoding) | 1024×1024 benchmark |
| FLUX.1 class | `UNETLoader ` + ` DualCLIPLoader ` + ` VAELoader` | CLIP-L + T5-XXL | FP8 weights are commonly used to reduce video memory usage |
| SD3 class | `UNETLoader ` + ` TripleCLIPLoader ` + ` VAELoader` | CLIP-L + CLIP-G + T5-XXL | Three encoders run in parallel, with a high proportion of video memory from the encoders |
| Video and multimodal models | It depends on the template | There are significant differences. | Give priority to using the official template to confirm the pairing of nodes and files |

The most direct way to determine whether a new model is natively supported is to check if there is a corresponding template in the built-in template library. The node diagram and download link provided by the template represent the verified file combinations of the current version. Models without templates usually rely on community-defined nodes and need to operate according to the corresponding project's README.

## 3.2 File Format and Numerical Accuracy

Priority use `.safetensors` or `.sft` Format. with `.ckpt`/`.pt` Compared with pickle serialization, safetensors only stores tensor data, does not execute arbitrary code, loads faster and has better security. ComfyUI does not natively support the GGUF quantization format. To use GGUF, a community-defined node needs to be installed. The official performance troubleshooting suggests giving priority to native formats (such as FP8 or native low-bit-weight) over GGUF to avoid additional conversion overhead.

**Table 3-2 Common Weight Precision and Trade-offs**

| Precision | Video memory usage | Picture quality and stability | Applicable circumstances |
|------|----------|--------------|----------|
| FP16 | Medium | General baseline | Most SD1.5 / SDXL weights |
| BF16 | Medium | The dynamic range is wider than that of FP16 and is less likely to overflow | New-generation large models, Ada and updated graphics cards |
| FP8 e4m3fn | It is approximately half of FP16 | The accuracy and range are balanced | Ada Lovelace and update the weights of large models on Gpus |
| FP8 e5m2 | It is approximately half of FP16 | Wider range and fewer tail numbers | Weights with large differences in numerical amplitude |
| FP32 | It is approximately twice that of FP16 | The value is the most stable, but the speed is the slowest | VAE decoding safety net, troubleshooting verification |

Accuracy exists not only in the weight file itself but can also be overridden by the startup parameters.`--fp16-unet `, `--bf16-unet `, `--fp8_e4m3fn-unet `, `--fp32-vae ` Etc. Parameters within the group are mutually exclusive, and only one is used at a time.`--fp16-vae ` There is a risk of generating black images, so it should be given priority when troubleshooting`--fp32-vae ` or`--cpu-vae`.

## 3.3 Prompt Word Encoding and Weight Grammar

`CLIP Text Encode (Prompt)` Convert the text to `CONDITIONING`. Positive prompt words describe the expected content, while negative prompt words suppress common flaws (such as ` text, watermark, blurry, low quality`" Negative prompt words are not necessary. For models like FLUX that use training paradigms outside classifier guidance, the negative column is often left blank and the CFG is set lower.

Common weighting grammar is to add a colon and a coefficient after a word or phrase, for example `(glass bottle:1.3)` Strengthen `(watermark:0.7)` Weakened `[detail:0.8]` Decay by step count. The multi-encoder model encodes each encoder separately, and the encoding length is constrained by the upper limit of the context of each encoder. When the prompt word is too long, the excess part will be truncated and the key description should be placed at the beginning.

`CLIP Set Last Layer ` The feature layer that the CLIP takes can be adjusted to affect the sensitivity of the prompt word to style and detail.`Conditioning (Combine)` with `Conditioning (Average)` It is used to merge multiple prompt words, such as concatenating global style conditions with local subject conditions.

## 3.4 LoRA and style overlay

LoRA is a low-rank fine-tuning weight, typically with a size of only tens to hundreds of MB, used for injecting art styles, characters, costumes or concepts. The link is `Load Checkpoint`(Or separate the main trunk and CLIP) →` LoraLoader `Downstream sampling and encoding, among which` LoraLoader `Output the modified version at the same time` MODEL `with` CLIP`:

```text
Load Checkpoint.MODEL ──> LoraLoader.model ──> KSampler.model
Load Checkpoint.CLIP  ──> LoraLoader.clip  ──> CLIP Text Encode.clip
```

`strength_model ` Control the influence intensity of the main trunk`strength_clip ` The control text encoder affects the intensity, and the two can be adjusted separately. The common starting point is that both are`0.8–1.0 `; When the style is too strong and causes the picture to crash, adjust it down first` strength_model `When the concept does not take effect, check whether the trigger word is correctly written into the prompt word and` strength_clip`Is it 0?

When multiple lorAs are connected in series, they should be connected in sequence `MODEL` with `CLIP` The sequence will affect the final fusion result. Stacking too much will occupy additional video memory and increase loading time. The compatibility of LoRA with the base model depends on the training base: LoRA with SD 1.5 cannot be directly used for SDXL or FLUX.

## 3.5 VAE and Decoding Quality

The diffusion process takes place in the latent space.`VAE Decode ` the`LATENT ` Restore to`IMAGE`. Most checkpoints come with matching VAEs. The separated model needs to explicitly load the corresponding VAE. Mismatching may result in color cast, overexposure, detail blurring or pure black images.

When decoding at high resolution, VAE is prone to triggering insufficient video memory. The mitigation methods are ranked from low to high in terms of cost: reducing the output size; Enable block VAE decoding (Tiled VAE, usually requiring custom nodes); to `--cpu-vae` Execute the VAE in memory; to `--fp32-vae` Eliminate the black graph caused by the overflow of FP16 values. After changing the VAE, first run a benchmark image with a fixed seed to compare the color bias, and then enter batch generation.

---

# Part IV: Sampling and Image Quality Control

## 4.1 Latent Space and Diffusion Links

The diffusion model does not iterate directly on pixels but gradually denoises in the latent space obtained by VAE compression. The latent space relative to pixels of SD 1.5 / SDXL/FLUX is usually compressed by 8 times: a 512×512 pixel map corresponds to a 64×64 latent variable, and 1024×1024 corresponds to 128×128. Therefore, the resolution doubles, and the latent variable area and computational load approximately increase fourfold.

`Empty Latent Image ` Be responsible for generating the pure noise starting point`batch_size ` Determine the number of parallel sheets for one sampling;`KSampler ` According to the`steps ` This time, the model is called for denoising.`VAE Decode` Complete the final decoding. After understanding this chain, many phenomena can be directly located: if the video memory crashes during the sampling stage, it is mostly due to excessive resolution or batch size; If the video memory crashes during the decoding stage, the VAE should be dealt with instead of the sampler.

## 4.2 KSampler Parameter Full Solution

**Table 4-1 `KSampler` Parameters and adjustable aperture**

| Parameter | Function | Common starting points | Adjust the direction |
|------|------|----------|----------|
| `seed` | Noise starting point number | Any integer | Fixed seeds for control experiments;`control_after_generate ` It can be set as`increment `, ` decrement `, ` randomize `or` fixed` |
| `steps` | Number of denoising iterations | SD1.5 / SDXL: 20-30 FLUX class: 20-28 | If it is too low, it will lack convergence; if it is too high, the returns will decline and it will take time to grow linearly |
| `cfg` | Conditional guided intensity | SD1.5 / SDXL: 5-8; FLUX class: 1-3.5 | The higher it is, the more it fits the prompt words. If it is too high, it is prone to oversaturation, burning or a stiff composition |
| `sampler_name` | Update the equation | `euler `, ` euler_ancestral `, ` dpmpp_2m `, ` dpmpp_2m_sde` | Determine the noise update strategy and randomness |
| `scheduler` | Noise level attenuation curve | `normal `, ` karras `, ` exponential `, ` simple `, ` beta` | `karras` Often retain more details at a low step count |
| `denoise` | The noise injection ratio of this sampling | Text-to-image `1.0`; "Picture as a picture ` 0.3–0.7` | The lower it is, the more the original image is retained; the higher it is, the closer it is to being regenerated |
| `model `/` positive `/` negative `/` latent_image` | "Required input | Provided by the upstream node | It will report if any input is missing `Required input missing` |

There is coupling among the parameters: low `steps`"Cooperate ` karras`Scheduling often achieves acceptable quality. high ` cfg`"With Gao ` denoise`Superimposition can easily damage the original structure of the image. with ` ancestral`or ` sde`The word sampler may still have additional randomness under each seed. When conducting strict controls, it is advisable to choose deterministic samplers as much as possible (such as ` euler`, ` dpmpp_2m`).

## 4.3 Selection of Samplers and Schedulers

**Table 4-2 Characteristics and Applicable Scenarios of Common Samplers**

| Sampler | Type | Feature | Applicable circumstances |
|--------|------|------|----------|
| `euler` | First-order certainty | Stable, fast, and conservative in details | Benchmark testing, ControlNet overlay, and the need for a stable composition |
| `euler_ancestral` | First-order randomization | Noise is injected at each step, with rich variations | Explore creative variants and pair them with lower steps |
| `dpmpp_2m` | Second-order multistep | Fast convergence, balanced details and speed | One of the preferred choices for general use, with stable performance in 20 to 30 steps |
| `dpmpp_2m_sde` | Second-order stochastic differential equation | The texture is fine and random | High-resolution fine retouching, realistic texture |
| `dpmpp_3m_sde` | Third-order stochastic differential equation | The calculation is heavier but the smoothness is better | Fine-tuning when there is sufficient video memory and time |
| `uni_pc `/` uni_pc_bh2` | Pseudo-numerical method | Low step numbers converge quickly | Pursue quick image production in 10 to 20 steps |
| `ddim` | Certainty | Established and stable, with controllable interpolation | Image-to-image and latent space interpolation |

The scheduler determines the sigma sequence for each step:`normal ` It is a universal baseline;`karras ` Allocate more steps to the low-noise stage, which is suitable for low steps.`exponential ` with`beta` Changing the shape of noise attenuation has a subtle impact on specific models and sampler combinations. When changing the model family, prioritize the use of the sampler and scheduler combinations in the template, and then replace and compare them item by item.

## 4.4 Resolution, aspect Ratio and batch size

SD 1.5 uses 512×512 as the training benchmark. Directly generating 1024×1024 is prone to duplicate objects or structural collapse. The correct approach is to first generate the image in 512×512 and then proceed with high-definition restoration. The SDXL and FLUX classes are based on approximately 1024×1024 and can deviate moderately.

**Table 4-3 Common Aspect Ratios and Pixel Sizes (Multiples of 8)**

| Proportion | SD 1.5 file | SDXL/FLUX file |
|------|-----------|---------------|
| 1:1 | 512×512 | 1024×1024 |
| 3:2 horizontal | 768×512 | 1216×832 |
| 2:3 Vertical | 512×768 | 832×1216 |
| 4:3 horizontal | 640×512 | 1152×896 |
| 16:9 Horizontal | 896×512 | 1344×768 |
| 9:16 Vertical | 512×896 | 768×1344 |

Taking the width and height as multiples of 8 can avoid the slight deformation caused by rounding the potential space size.`batch_size ` The increase in video memory usage is approximately linear. When generating multiple different seeds, you can use`control_after_generate ` Let it be`increment ` It should be coordinated with the number of batches in operation, without the need to infinitely increase the number of individual batches`batch_size`.

## 4.5 K Sampler Advanced: Segmented control

`KSampler Advanced ` Disassemble the sample into`add_noise `, ` start_at_step `, ` end_at_step `, ` return_with_leftover_noise`Equal parameters are used to divide a denoising process into two or more segments. There are three typical applications:

1. **Segmented sampling** The first paragraph `start_at_step = 0`, ` end_at_step = 12 `, ` return_with_leftover_noise = enable `Output the latent variable of the semi-finished product; The second paragraph starts from` start_at_step = 12`Continue until the end. You can insert ControlNet, area conditions or change the prompt words between the two paragraphs.
2. **Generate images from the text first and then redraw some parts** Replace conditions or superimpose masks between two segments to control the denoising range where changes occur.
3. **Refined scheduling** During the low-noise stage, CFG can be increased or decreased separately to suppress overexposure or supplement details.

Attention `KSampler Advanced` the `steps` Represents the scale of total steps `start_at_step` with `end_at_step` All fall within this scale; The schedulers and samplers of the two samplers are best kept consistent; otherwise, the noise levels will be discontinuous.

---

# Part V: Practical Workflow Formula

## 5.1 Adjust the text-to-image skeleton by model family

The 7-node skeleton of the first article is applicable to SD 1.5. When migrating to SDXL, the main change was the use of checkpoint with a dual-text encoder.`CLIP Text Encode` It can still be connected as usual, but the resolution has been increased to approximately 1024×1024, and the common CFG range has been reduced to 5-7.

When migrating to the FLUX class split model, the skeleton forks into three loading chains:

```text
UNETLoader.MODEL          ──> KSampler.model
DualCLIPLoader.CLIP       ──> CLIP Text Encode.clip
VAELoader.VAE             ──> VAEDecode.vae
Empty Latent Image.LATENT ──> KSampler.latent_image
```

The FLUX class model is commonly used `cfg = 1.0–3.5` Negative prompt words can be left blank. Common combinations of text encoders are `clip_l` with `t5xxl_fp8_e4m3fn` Type selection `flux`. The specific file pairing is subject to the built-in template. Different quantified versions may need to be adjusted ` weight_dtype`.

## 5.2 Raw Image (Img2Img)

Image-to-image encoding involves converting existing images into latent variables, injecting some noise, and then denoising them. It is suitable for style transfer, local color change, and fine-tuning composition.

```text
Load Image.IMAGE ──> VAE Encode.samples   (VAELoader.VAE ──> VAE Encode.vae)
VAE Encode.LATENT ──> KSampler.latent_image
KSampler.denoise = 0.35 ~ 0.65
KSampler.LATENT ──> VAE Decode ──> Save Image
```

`denoise ` It's the core knob:`0.2–0.35 ` Only a light touch is done to ensure a uniform texture.`0.4–0.6 ` Obvious changes to the drawing style and local elements are allowed.`0.7 ` The original structure of the above image disintegrated rapidly and was close to being regenerated. The input image size is approved`Load Image ` Followed by`Image Scale ` or`ImageRescaleToDimension ` Unify to the target resolution and avoid conflicts`VAE Encode` There is a dimensional conflict in the downstream conditions.

## 5.3 Partial Repainting (Inpaint)

Local redrawing only regenerates in the area covered by the mask, while the rest of the pixels remain unchanged. ComfyUI offers two common paths.

**Path A: Integrated redrawing model.** Use the dedicated inpaint checkpoint in `Load Image` Followed by `Load Image As Mask` Or draw the mask with the Canvas Mask editor, and then `VAE Encode (for Inpaint)` Receive both the image and the mask simultaneously and send the result in `KSampler` with `VAE Decode`.

**Path B: General model + Masking latent variables.** Use a regular checkpoint first `VAE Encode` The entire picture, then pass `Set Latent Noise Mask` the `MASK` Connect to the latent variable to make the sampling only rewrite the mask area; It can also be used `InpaintModelConditioning` Nodes package the original image, masks and conditions to the ordinary model, and the details are usually retained more coherently.

The quality of the mask determines whether the seams are natural. When editing the mask, slightly expand the edges by 2 to 4 pixels and combine it with a soft feathering effect to reduce the color difference at the boundaries.`denoise ` Often`0.6–0.85 ` If the starting tone is too low, the content cannot be changed; if it is too high, new objects are likely to be created at the boundary. When the redrawn area is large, it should be appropriately reduced`cfg` And keep the prompt words similar to the original image.

## 5.4 High-definition Restoration and Magnification

A common strategy to balance quality and video memory is to produce a good composition at a low resolution and then zoom in. The two routes each have their own focuses:

1. **Latent space amplification + secondary sampling.** `LatentUpscaleBy ` or`Upscale Latent ` the`LATENT ` Enlarge by 1.5 to 2 times and then connect the second one`KSampler `, ` denoise `set` 0.35–0.55 `, ` steps`Set 10 to 20. The advantage is that it fills in new details that match the prompt words, and the picture is harmonious. The drawback is that it takes a long time and improper parameters can change the details of the main body.
2. **Pixel super-resolution model.** `VAE Decode ` Followed by`Upscale Image Using Model `"Loading` RealESRGAN_x4plus `Wait for the model) or` Image Scale By `"Cooperate` Image Sharpen`. The advantages are speed, stability and no change in composition. The drawback is that it will not create new semantic details, and excessive sharpening will result in artifacts.

**Table 5-1 Comparison of Two Magnification Routes**

| "Dimension" | Latent space amplification + secondary sampling | Pixel super-resolution model |
|------|----------------------|--------------|
| Semantic details | New details can be generated | Only interpolation and texture enhancement are performed |
| Time-consuming | Higher | Lower |
| Peak video memory | It is relatively high. Attention should be paid to the size of the latent variable | It mainly occurs in the decoding and super-resolution stages |
| Risk control | Control denoise and seed | Control the magnification and sharpening intensity |

When decoding or super-time-sharing at ultra-high resolution (such as 2K and above), the image can be processed in blocks and then combined, avoiding the need to load the entire image into the video memory at once. Most of the relevant block nodes are provided by custom node packages.

## 5.5 ControlNet Structure Guidance

ControlNet constrains the spatial structure through additional conditions. Common forms include Lineart (Canny/line art), Depth (Depth), OpenPose (open Pose), normal and semantic segmentation. The core link is:

```text
Load Image ──> Preprocessor (e.g Canny) ──> Apply ControlNet.control_net
Load ControlNet Model ─────────────────> Apply ControlNet.control_net
CLIP Text Encode.CONDITIONING ─────────> Apply ControlNet.conditioning
Apply ControlNet.CONDITIONING ─────────> KSampler.positive
```

`Apply ControlNet ` Key parameters:`strength ` Control the overall guiding intensity`start_percent ` with`end_percent ` Control the denoising interval at which the guidance takes effect. The starting point can be set.`strength = 0.7–1.0 `, ` start_percent = 0.0 `, ` end_percent = 1.0 `; When the picture is overly restricted by the reference image, it will be downgraded` strength `Or end the guidance in advance; Improve when the structure is disobedient` strength`Or check whether the preprocessor parameters (such as the high and low thresholds of Canny) have extracted clear edges.

The ControlNet weights must match the main model family: ControlNet of SD 1.5 cannot be used for SDXL or FLUX, and compatibility among the various variants of SDXL also needs to be confirmed. ControlNet will consume additional video memory. When multiple channels are connected in parallel, the resolution will be reduced first or dynamic offloading will be enabled.

## 5.6 Regional Composition and Condition Combination

A single positive prompt word is difficult to precisely constrain the positions of multiple subjects. Available `Conditioning (Set Area)` Limit a certain condition to a rectangular area and then use it `Conditioning (Combine)` or `Conditioning (Average)` Synthesize with global conditions; The regional coordinates should be filled in according to the node instructions using normalized proportions or latent space coordinates.

**Typical uses of Conditioning (Set Area) ** Bind the "Red-clothed figure" in the left half and the "blue background building" in the right half. The global conditions are responsible for the picture quality and lighting. Attribute crosstalk may occur between regions. The solution is to first ensure that the global prompt words do not contain conflicting subject words, and then moderately increase it `cfg` Or use more explicit regional boundaries.

Prompt Scheduling is passed `Conditioning (Set Area)` Other time control nodes make certain words only take effect in the early or late part of denoising, such as locking the composition in the early part and enhancing the material details in the late part.

## 5.7 Batch Generation and Queues

There are four levels of mass production:

- Single-batch parallelism: Improvement `Empty Latent Image` the `batch_size` Suitable for low resolution and sufficient video memory.
- Task queue: Raise the running bar **Batch count ** For the same workflow, follow `control_after_generate` Queue up and execute the seeds in sequence.
- Input batch processing `Load Image Batch` or `Batch Images` Merge multiple input images into one `IMAGE` Batch, the raw image production line processes each image one by one.
- Parameter scanning: Traverse the seed, CFG, and LoRA strengths using numerical nodes or custom loop nodes to generate a control matrix at one time.

In the queue mode **Run (Instant) ** It is suitable for parameter adjustment and graph output simultaneously, but it will continuously occupy the GPU. Remember to switch back before the batch task is completed **Run ** Avoid mistakenly triggering a large number of tasks.

## 5.8 Video, audio, 3D and API nodes

The template library has covered video, audio and 3D workflows beyond images, such as image-to-video, text-to-video and image-to-3D conversion. This type of model is more sensitive to video memory and timing length. The number of frames, duration, and sampling steps will all increase the computational load. For the first run, you should first select the lowest duration and resolution provided by the official template. After confirming that the link is running smoothly, you can then increase it.

**API node ** Connect third-party cloud models to the canvas in the form of nodes to cover some large language models, videos, 3D and image services. Its operation relies on the network, account login and points deduction, which belongs to the explicit networking function. Local-first workflows do not need to be enabled, nor should API nodes be treated as default links. If the enterprise environment restricts outbound connections, it is necessary to first verify the required domain name before deciding whether to use it.

---

# Article 6: Expansion, Automation and Collaboration

## 6.1 ComfyUI Manager

ComfyUI-Manager is now included in the Comfy Org maintenance. The desktop version is installed by default, while the portable version and manual installation are available `git clone https://github.com/Comfy-Org/ComfyUI-Manager.git` Put in `ComfyUI/custom_nodes` Then restart. It offers five commonly used capabilities: searching for and installing custom nodes from the registry, detecting and one-click installing missing nodes in the workflow, updating or disabling existing nodes, managing model downloads, and saving pre-update snapshots.

After importing the external workflow, click on Manager **Install Missing Custom Nodes ** Select the corresponding channel. After installation, restart ComfyUI as prompted. Version rollback is accomplished through the node version switch of the Manager or by entering the corresponding node directory `git tag` with `git checkout <tag>` Reinstall the dependencies after switching. Nodes manually installed in ZIP format do not have Git history and cannot be rolled back in this way.

Multi-node dependency conflicts are common issues: if they occur after updating ComfyUI or a certain node package `ImportError` or `No module named...` First, check which node the package name in the error report belongs to, then reinstall or downgrade the dependency in the correct Python environment. If necessary, restore the entire environment with a snapshot.

## 6.2 Installation Boundaries and Security of Custom Nodes

Custom nodes are developed by community authors, and the code runs in the native Python process when the workflow is executed. The installation principles are as follows:

1. Give priority to obtaining through ComfyUI Manager or Comfy Registry, and verify the author, repository address and update time.
2. When installing manually, first make sure Git is available `git --version`), cloned to ` ComfyUI/custom_nodes`Install this node again ` requirements.txt`Dependence in it.
3. Dependencies must be loaded into ComfyUI's own environment: manual installation uses those within the virtual environment `pip` For the portable version `python_embeded\python.exe -m pip` The desktop version uses the in-app terminal. Installing Python into the system will cause dependencies to "appear installed but still report missing".
4. After installation, restart ComfyUI and verify it with the minimum workflow of this node. When problems occur, first disable all custom nodes and retest with the default workflow to distinguish between core faults and extended faults.

**Table 6-1 Dependency installation commands corresponding to the three installation forms**

| "Form" | Python Interpreter | Example of dependency installation command |
|------|---------------|------------------|
| Manual installation (conda/venv | Activated environment `python` | `pip install -r custom_nodes/<Node name>/requirements.txt` |
| Windows Portable Edition | `python_embeded\python.exe` | `python_embeded\python.exe -m pip install -r ComfyUI\custom_nodes\<Node name>\requirements.txt` |
| Comfy Desktop | In-app integrated terminal | It can be automatically handled by the Manager or executed in the corresponding built terminal with the application's built-in interpreter |

## 6.3 Subgraphs, Grouping and Application Modes

When the canvas size increases, it can be used **Group ** Selecting and categorizing the relevant nodes changes the visual organization. **Subgraph ** Converting a group of nodes into subgraph nodes with input and output ports can be used as independent modules to repeatedly insert into different workflows, and common subgraphs can be added to the node library.

**App Mode ** Packaging the workflow into a linear form interface, hiding nodes and connections, and only exposing the input items that need to be filled in, is suitable for delivery to collaborators who are not familiar with node graphs. The same workflow JSON is still executed internally, with the same reproducibility.

The node document can be found on the right panel **Info ** Page view Hover the mouse over the port or control to read the type and value range. Developing the habit of reading the Info before reusing others' nodes can prevent the misuse of a large number of parameters.

## 6.4 Workflow JSON, API Format and Local Script Invocation

The JSON (UI format) saved on the canvas contains node coordinates, dimensions, colors, grouping and connection information, and is oriented towards the editor. **API format ** Only retain the node classes, input connections and control values required for execution, and submit to the server. The two are through the menu **File → Export (API) ** Mutual conversion; Before submitting a task with a script, the API format must be exported first. The UI format cannot be directly posted to the server.

The main interfaces of the server are as follows:

**Table 6-2 Commonly Used Local HTTP and WebSocket Interfaces**

| Interface | Method | Purpose |
|------|------|------|
| `/prompt` | POST | Submit the API format workflow and return `prompt_id` |
| `/history/{prompt_id}` | GET | Query the execution history and output file name |
| `/view` | GET | Read the generated image or preview, with parameters including `filename`, ` subfolder `, ` type` |
| `/upload/image` | POST | Upload input images or masks |
| `/ws` | WebSocket | Receive execution progress, node status and completion events |

The following example uses the Python standard library to submit an API format workflow to the local service and poll the results, without relying on third-party libraries or sending external network requests:

```python
import json
import time
import urllib.request

BASE = "http://127.0.0.1:8188"


def post_json(path, payload):
    data = json.dumps(payload).encode("utf-8")
    req = urllib.request.Request(
        BASE + path, data=data, headers={"Content-Type": "application/json"}
    )
    with urllib.request.urlopen(req, timeout=30) as resp:
        return json.loads(resp.read().decode("utf-8"))


def get_json(path):
    with urllib.request.urlopen(BASE + path, timeout=30) as resp:
        return json.loads(resp.read().decode("utf-8"))


def run_workflow(api_json_path):
    with open(api_json_path, encoding="utf-8") as f:
        prompt = json.load(f)
    result = post_json("/prompt", {"prompt": prompt})
    prompt_id = result["prompt_id"]
    while True:
        history = get_json("/history/" + prompt_id)
        if prompt_id in history:
            outputs = history[prompt_id].get("outputs", {})
            return [(node_id, item.get("images", []))
                    for node_id, item in outputs.items() if item.get("images")]
        time.sleep(0.5)
```

Before calling, it is necessary to ensure that ComfyUI is already on this machine `8188` The port is running, and `api_json_path` Pointing to **Export (API) ** Exported file. "Returned `images` The entry contains `filename`, ` subfolder `, ` type `"Splicing`/view?filename=...&subfolder=...&type=...` The image can then be retrieved. It is recommended to switch in the production environment `/ws` Monitor progress and errors to avoid high-frequency polling.

## 6.5 Local Priority and Offline Practices

The open-source version of ComfyUI is designed to run in a completely disconnected environment: model weights are pre-downloaded `models/` Custom nodes are installed and version-fixed from controlled sources, and the workflow is managed in local JSON format to generate result writes `output/`. The installation package itself does not upload the generated content to the Internet. Network connection behaviors mainly come from template downloads, model links, Manager registry queries, and explicit API nodes.

In scenarios where strict offline operation is required or data does not leave the internal network, the following boundary configurations can be made:

- Use local model files and do not enable nodes pulled online from Hugging Face or Civitai;
- Do not place API nodes, online fonts, or remote resource references in the workflow;
- First, verify the dependency integrity of the fixed ComfyUI and custom node versions in the internal network environment.
- Remote access is only bound to the internal network address.`--listen 192.168.x.x`), not directly exposed to the public network; When external network access is required, superimpose reverse proxy and authentication.

---

# Article 7 Performance Tuning and Troubleshooting

## 7.1 Video Memory Budget and Loading Strategy

The memory usage of a single run consists of four parts: the diffusion backbone weight, the text encoder weight, the VAE weight, as well as the activation tensor and latent variables during sampling. Dynamic VRAM and asynchronous weight offloading are enabled by default on supported NVIDIA/AMD devices, moving temporarily unused weights to CPU memory as needed to reduce resident video memory.

**Table 7-1 Sequence of Handling when Video Memory is Insufficient**

| Sequence | Measures | Cost | Applicable stage |
|------|------|------|----------|
| 1 | Reduce the resolution or `batch_size` | The output scale becomes smaller. | Before sampling |
| 2 | Close other processes that occupy the GPU | no | The entire journey |
| 3 | Use separate loading with FP8 / BF16 weights | It may slightly affect the details | Model loading |
| 4 | `--reserve-vram 2` Reserve video memory for the system | The available video memory is slightly reduced | Startup parameters |
| 5 | `--lowvram `/`--novram` | The unloading increases and the speed decreases | Startup parameters |
| 6 | `--cpu-vae` Or block VAE decoding | Slower decoding | Decoding stage |
| 7 | `--cache-none `/`--disable-smart-memory` | The increase in repeated calculations | Startup parameters |
| 8 | `--cpu` | It's extremely slow and only serves as a safety net | Without GPU |

VRAM mode parameters `--gpu-only`, `--highvram `, `--lowvram `, `--novram `, `--cpu ` Mutually exclusive, only one can be chosen at a time. When dynamic VRAM is enabled`--lowvram ` No additional effects are produced;`--novram ` For`--lowvram ` A situation where it is still insufficient.`--fp16-vae ` There is a risk of black images. When checking for black images, change to`--fp32-vae ` or`--cpu-vae`.

## 7.2 Quick Check of Startup Parameters

**Table 7-2 High-frequency Startup Parameters**

| Parameter | Function |
|------|------|
| `--listen [IP]` | Listening address; When no IP address is written, it listens to all IPv4 / IPv6 interfaces and is available for local area network access |
| `--port 8188` | Specified port, default 8188 |
| `--disable-auto-launch` | It does not automatically open the browser when starting up and is suitable for server mode |
| `--lowvram `/`--novram `/`--highvram `/`--cpu` | Video memory operation mode: Mutual exclusion |
| `--reserve-vram 2` | Reserve 2 GB of video memory for the operating system |
| `--fp16-unet `/`--bf16-unet `/`--fp8_e4m3fn-unet` | Diffusion backbone accuracy, mutual exclusion within the group |
| `--fp32-vae `/`--cpu-vae` | VAE accuracy and placement position are often used for black graphs and decoding OOM |
| `--preview-method auto` | Sampling preview method, optional `none`, ` auto `, ` latent2rgb `, ` taesd` |
| `--cache-none `/`--cache-lru N `/`--cache-classic` | Cache strategy, mutual exclusion |
| `--use-split-cross-attention` | Use handwritten split attention to bypass the SDPA/cuDNN issues of specific platforms |
| `--cuda-device all` | Restore all visible Gpus in a Windows multi-card environment |
| `--output-directory PATH `/`--models-directory PATH` | Overwrite the default output and the model directory |

The complete list is available locally `python main.py --help`"Accurate. The "one-click acceleration parameters" circulating in the community often backfire. The official performance troubleshooting suggests retaining only a few parameters necessary for network and video memory adaptation, and prioritizing benefits from updating PyTorch and graphics card drivers.

## 7.3 Common Error Diagnosis Matrix

**Table 7-3 Symptoms, Root Causes and First-Round Repair**

| Symptoms | Common root causes | First round of restoration |
|------|----------|----------|
| `CUDA out of memory` Or system freeze | The resolution, batch or model stack exceeds the video memory | Reduce the resolution and batch, close other GPU programs, and enable the low memory mode |
| `Required input missing` | The node must be entered as not connected | Complete the connection between the node name and the input name in the error report |
| `Can't Find Custom Node`/ Red missing node | The custom node is not installed, has been renamed, or the ComfyUI version is too old | One-click installation of missing nodes by Manager; Synchronously update the core and extensions |
| `xxx.safetensors is missing` | The weights are not in the corresponding category directory, or the file names are inconsistent | Enter the directory indicated by the error report and click `R` Refresh or restart |
| Generate pure black images or color bias | VAE does not match the model, FP16 VAE overflows, and conditional chain errors | Try changing the matching VAE `--fp32-vae`/`--cpu-vae` Temporarily bypass the super-resolution node |
| `Torch not compiled with CUDA enabled` | The PyTorch wheel does not match the back end of the graphics card | NVIDIA reinstalls the CUDA version of the wheel; Intel modified XPU version, do not install CUDA packages |
| The GPU is not recognized | The driver is too old, multi-card visibility is limited, or the backend is not ready | `nvidia-smi ` Check the driver, upgrade PyTorch, and try multiple Windows cards`--cuda-device all` |
| The first attention layer of the Blackwell graphics card reported an error | By default, PyTorch selects cuDNN for SDPA and has no valid execution plan | Confirm CUDA 12.8+ PyTorch, start up and add `--use-split-cross-attention` |
| The generation has significantly slowed down | Frequent weight offloading, cache shutdown, GGUF conversion overhead, and outdated drivers | Update PyTorch and its drivers, remove GGUF nodes and models, and reduce the number of models loaded simultaneously |
| The output image remains unchanged after the parameters are modified | The seed is fixed and the upstream hit cache, and the connection is not connected to the actual effective control | Check the connection and `control_after_generate`"`--cache-none` Restart verification |

## 7.4 Systematic investigation process

When encountering a running failure, narrowing down the range in a fixed order can prevent blind reinstallation

1. Click on the error pop-up window **Show report ** Record the exception type, the names of the involved nodes and the missing input/file name.
2. Run a graph with the built-in default workflow. The default workflow passes, indicating that the core and backend are normal. The problem lies mainly in the model or custom nodes.
3. Temporarily disable all custom nodes and then re-run the original workflow. After disabling, restore and check each extension and dependent version one by one. It still failed after being disabled. Switch to the core and model.
4. Check the directory where the model file is located, the file name and the type of loading node to confirm that the model family matches the node.
5. View the complete error report of the startup terminal with the browser Console (F12 → Console), and provide the minimum reproducible workflow JSON if necessary.

Before submitting a problem report, the following should be prepared: operating system, ComfyUI version, Python and PyTorch versions, GPU model and driver, installation form, reproduction steps, complete terminal error reports and workflow JSON. Core issues should be reported to the ComfyUI repository, desktop issues to the Comfy-Desktop repository, front-end issues to the ComfyUI_frontend repository, and custom node issues should be contacted with the corresponding author.

## 7.5 Performance Measurement Methods

To compare the optimization effect, control variables are needed; otherwise, the video memory cache and randomness will mask the real differences. The reproducible measured process is as follows:

1. Fixed workflow JSON, model file, resolution `steps`, ` cfg `, ` sampler_name `, ` scheduler `with` seed `; the` control_after_generate `Let it be` fixed`.
2. After the service restarts, run a warm-up run first to bring the model loading and cache to a stable state, and then record the running time of the subsequent 3 to 5 times.
3. Record the time consumption of queuing waiting, model loading, sampling execution and VAE decoding respectively; The node execution information of the ComfyUI terminal and the right panel can assist in locating bottlenecks.
4. Use system monitoring to record peak video memory and peak memory, and distinguish between sampling OOM and decoding OOM.
5. Each time, only one variable (such as precision, startup parameters or VAE) is changed. Under the same input, the time consumption and image quality are compared to avoid misjudgment caused by simultaneous changes in multiple parameters.

---

# Appendix A Terminology, Misconceptions and Exercises

## A.1 Terminology Comparison

**Table A-1 Comparison of Core Terms**

| Terminology | Meaning |
|------|------|
| "Node | A module for completing a single processing step, including input, output and controls |
| "Link | A directed connection for transmitting specific types of data between ports of the same color |
| Workflow | A directed acyclic graph composed of nodes and connections can be serialized into JSON |
| "Checkpoint | A weight file that packages the diffusion backbone, text encoder and VAE together |
| Latent variable | The low-dimensional representation after VAE compression, the actual object of diffusion sampling |
| "Conditioning | The tensor of the prompt word after being converted by the text encoder can be superimposed or controlled net |
| Sampler | An algorithm for denoising and updating latent variables step by step according to the given equation |
| Scheduler | Determine the sequence of sigma noise levels at each step |
| CFG | Classifier-Free Guidance, conditional guidance intensity coefficient |
| Denoise | The proportion of re-injected noise in graph-to-image generation or secondary sampling |
| VAE | Variational Autoencoder is responsible for the conversion between pixel images and latent variables |
| LoRA | Low-Rank Adaptation fine-tune the small weights of the main body and text understanding in low-rank increments |
| ControlNet | An additional network generated by spatial conditions such as edge, depth, and posture constraints |
| Partial execution | Only recalculate the nodes where the input or parameters have changed and their downstream mechanisms |
| API format | Remove coordinate and style information, supply `/prompt` Submitted streamlined workflow JSON |

## A.2 Common Misunderstandings

**The higher the resolution, the better the picture quality. ** Generating directly beyond the model's training benchmark resolution often leads to subject duplication and loose structure. First, determine the composition according to the reference resolution, and then perform latent space secondary sampling or super-resolution to ensure more stable quality.

**The larger the CFG, the more it fits the prompt words. ** Excessively high CFG can cause oversaturation, burnt texture and stiff composition. Flux-like models typically operate within the range of 1 to 3.5. Using SDXL's 7 to 8 would actually deteriorate.

**"Once the seed is fixed, it can definitely be reproduced." ** If the sampler is random (such as.`euler_ancestral `, ` dpmpp_2m_sde`If nodes with unfixed seeds are mixed in the workflow, the reproduction will still drift. Cache strategies and driver version changes may also bring about minor differences.

**"The model was installed but couldn't be seen in the drop-down box." ** Placing the file in the wrong category directory, unsupported file extensions, ComfyUI not being refreshed, or a damaged model file can all result in a missing list. According to the `R` Refresh and check the directory and file name.

**If the custom node report is missing, it means that ComfyUI is broken. ** Most of the errors in the import workflow come from third-party nodes not being installed or having version mismatches. First, verify the core with the default workflow, and then handle the extensions.

**"GGUF is an officially natively supported format for saving video memory." ** ComfyUI does not natively support GGUF and requires additional custom nodes. The official performance recommendation gives priority to using native formats such as FP8.

## A.3 Study Checklist

- Be able to explain separately `MODEL`, ` CLIP `, ` VAE `, ` CONDITIONING `, ` LATENT `, ` IMAGE `, ` MASK`The sources and destinations of seven types of data.
- Be able to independently build a 7-node text-to-image workflow from a blank canvas and explain the function of each connection line.
- It can select the resolution, precision and offloading strategy according to the size of the video memory, and locate whether the OOM occurs in the sampling or decoding stage.
- Be able to distinguish between integrated checkpoint and separated loading, and correctly place various model files.
- Be capable of creating image-to-image, partial redrawing and high-definition restoration, and provide explanations `denoise` The differences in values at three locations.
- It can select the weights that match the model family for ControlNet and adjust them `strength` And the effective range.
- It can export API format workflows through the local machine `/prompt` The interface submits and retrieves the result.
- Troubleshooting can be carried out in the order of "default workflow → Disable custom nodes → Check errors → minimum reproduction".

## A.4 Self-test questions

1. Why in the text-to-image workflow `KSampler` The output cannot be directly connected `Save Image`?
2. Only by modifying the negative prompt words and re-running, which nodes will recalculate and which will hit the cache?
3. `denoise = 0.5` Are the semantics of image-to-image and high-definition restoration secondary sampling the same?
4. Put the ControlNet weights of SD 1.5 into `models/controlnet` What problems will arise if it is later used for SDXL?
5. When the resolution is raised from 512×512 to 1024×1024, approximately how many times does the latent variable area and the sampling calculation amount become?
6. What are the differences between API format and UI format workflow JSON? What will happen if you directly POST the UI format?
7. A pure black image has been generated and it has been confirmed that the prompt word and seed are normal. In what order should the troubleshooting be carried out?
8. Install custom nodes in Windows Portable `requirements.txt` Why can't the system be used `python`?

Key points of the answer: 1 `KSampler` The output is `LATENT` It needs to pass `VAE Decode` Convert to `IMAGE`. 2. Negative ` CLIP Text Encode`And its downstream ` KSampler`, ` VAE Decode `, ` Save Image `Recalculation` Load Checkpoint `, ` Empty Latent Image `And forward encoding hit cache. 3. The numerical meanings are the same (noise injection ratio), but the objects of action are different: image-to-image acts on the latent variables encoded in the original image, while high-definition restoration acts on the latent variables after magnification. 4. Architecture mismatch can result in minor issues such as boot failure and abnormal screens, and in severe cases, loading errors. 5. The side length of the latent variable doubles, and the area and computational load approximately increase fourfold. 6. The API format does not include coordinates and styles and uses node input mapping. The direct POST UI format usually fails to verify. 7. Verify VAE matching → Test`--fp32-vae `/`--cpu-vae `→ Temporarily bypass super-resolution and custom post-processing → Check the integrity of the conditional chain and model file. 8. The portable version uses the built-in interpreter` python_embeded\python.exe`Installing Python into the system is ineffective for the portable version's runtime environment.

---

# Appendix L Version Context and Reference Materials

## L.1 Evolution of Capabilities and Forms

**Table L-1 Key Capability Context of ComfyUI**

| "Stage | Representativeness capacity | Usage Tips |
|------|------------|----------|
| Early | Nodal SD 1.5 pipeline:`Load Checkpoint `"+ Double"` CLIP Text Encode `+` KSampler `+` VAE Decode` | Understanding this skeleton can be transferred to most new models |
| Extension period | Community custom node ecosystem, ComfyUI-Manager, ControlNet, AnimateDiff and various post-processing packages | Dependency installation must use ComfyUI's own Python environment |
| Multi-model period | SDXL dual encoders, separated UNet/CLIP/VAE, LoRA superposition, FP8 weights | Confirm the file pairing with the official template |
| Platformization | Comfy Desktop, Comfy Cloud, built-in template library, API nodes, Subgraph and App Mode | The local and cloud share the workflow JSON, and the networking function is explicitly enabled by task |
| "Engineering" | Dynamic VRAM and Asynchronous Offloading `extra_model_paths.yaml` API deployment and workflow metadata | When multiple versions coexist, snapshots and fixed dependencies should be given priority |

The interface and parameters of ComfyUI iterate rapidly. For specific menu names, shortcut keys, and startup parameters, please refer to the official documentation of the current version `python main.py --help`"Accurate.

## 1.2 Official Documentation Index

**Table 1-2 Official Information Entry**

| Theme | Entrance |
|------|------|
| The homepage of the document and the Chinese entry | `https://docs.comfy.org/zh` |
| Manual installation and startup parameters | `https://docs.comfy.org/installation/manual_install `, ` https://docs.comfy.org/development/comfyui-server/startup-flags` |
| Comfy Desktop | `https://docs.comfy.org/zh/installation/desktop/overview` |
| The first workflow | `https://docs.comfy.org/get_started/first_generation` |
| Workflow, nodes and connections | `https://docs.comfy.org/basic-concepts/workflow `, ` https://docs.comfy.org/basic-concepts/links` |
| Model and Custom nodes | `https://docs.comfy.org/basic-concepts/models `, ` https://docs.comfy.org/basic-concepts/custom-nodes` |
| Overview of the interface | `https://docs.comfy.org/interface/overview` |
| Troubleshooting | `https://docs.comfy.org/troubleshooting/overview` |

## References

[1] Comfy Org.ComfyUI official documentation: Workflow, Nodes and Connections.https://docs.comfy.org/basic-concepts/workflow

[2] Comfy Org. Your First Image in ComfyUI: Build a Text-to-Image Workflow. https://docs.comfy.org/get_started/first_generation

[3] Comfy Org. Install ComfyUI Manually (Windows, macOS, Linux). https://docs.comfy.org/installation/manual_install

[4] Comfy Org. Comfy Desktop Overview. https://docs.comfy.org/zh/installation/desktop/overview

[5] Comfy Org. Comfy Cloud: run ComfyUI in your browser. https://docs.comfy.org/get_started/cloud

[6] Comfy Org. ComfyUI Interface Overview. https://docs.comfy.org/interface/overview

[7] Comfy Org. ComfyUI Links: How Node Connections Work. https://docs.comfy.org/basic-concepts/links

[8] Comfy Org. ComfyUI Models: Files, Folders, and Loader Nodes. https://docs.comfy.org/basic-concepts/models

[9] Comfy Org. Custom Nodes. https://docs.comfy.org/basic-concepts/custom-nodes

[10] Comfy Org. Startup Flags reference. https://docs.comfy.org/development/comfyui-server/startup-flags

[11] Comfy Org. Troubleshooting Overview. https://docs.comfy.org/troubleshooting/overview

[12] Comfy-Org.ComfyUI source code repository.https://github.com/Comfy-Org/ComfyUI

[13] Comfy-Org.ComfyUI-Manager repository.https://github.com/Comfy-Org/ComfyUI-Manager

[14] Comfy-Org.ComfyUI_frontend repository.https://github.com/Comfy-Org/ComfyUI_frontend
