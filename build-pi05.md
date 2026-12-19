
## Prerequisite
```bash
git clone --recurse-submodules git@github.com:Physical-Intelligence/openpi.git

# Or if you already cloned the repo:
git config --global --add safe.directory /media/yangtx/Data2/LinuxProjects/robotics/openpi
git submodule update --init --recursive

# uv venv --python 3.12.0 --python-preference only-managed .venv-openpi
source ~/robotics/.venv-openpi/bin/activate
uv sync
sudo apt install -y clang   # skip if already installed
CC=clang GIT_LFS_SKIP_SMUDGE=1 uv pip install -e .
```

## Work with IsaacSim

combine π0.5 (Physical Intelligence's vision-language-action model) with NVIDIA Isaac Sim is to run them in separate environments connected over a lightweight client–server bridge. Keeping them decoupled avoids Python, CUDA, and JAX/PyTorch dependency conflicts

```mermaid
flowchart LR
    subgraph IsaacSim["Isaac Sim Environment (.venv)"]
        direction TB
        Scene["USD Scene & PhysX (franka.usd, Objects)"]
        Sensors["Sensors & State (RGB Cameras, Joint/Gripper State, Prompt)"]
        Client["openpi-client (WebsocketClientPolicy + ActionChunkBroker)"]
        Controller["Robot Articulation Controller"]

        Scene --> Sensors
        Sensors --> Client
        Client -->|"Single-step action"| Controller
        Controller -->|"Joint targets"| Scene
    end

    subgraph Bridge["Network Bridge"]
        direction TB
        WS["WebSocket ws://host:8000 (msgpack_numpy)"]
    end

    subgraph OpenPi["π0.5 Policy Server (.venv-openpi / JAX or PyTorch)"]
        direction TB
        Server["serve_policy.py (WebsocketPolicyServer)"]
        Pre["Input Transforms (Resize, Normalize, Tokenize Prompt & State)"]

        subgraph Pi05["π0.5 VLA Model (Pi0, pi05=True)"]
            direction TB
            SigLIP["SigLIP Vision Encoder (So400m/14)"]
            VLM["PaliGemma VLM Backbone (Gemma)"]
            Expert["Action Expert (Gemma + adaRMS, Flow Matching)"]

            SigLIP -->|"Visual tokens"| VLM
            VLM -->|"Prefix KV cache"| Expert
        end

        Post["Output Transforms (Unnormalize Action Chunk)"]

        Server --> Pre
        Pre -->|"RGB images"| SigLIP
        Pre -->|"Prompt + discrete state tokens"| VLM
        Expert -->|"Continuous action chunk"| Post
        Post --> Server
    end

    Client -->|"Obs: images, state, prompt"| WS
    WS -->|"Unpacked obs"| Server
    Server -->|"Packed action chunk"| WS
    WS -->|"Action chunk (H steps)"| Client
```

```mermaid
flowchart LR
    subgraph IsaacSim["Isaac Sim Environment (.venv)"]
        direction TB
        Scene["USD Scene & PhysX (franka.usd, Objects)"]
        Sensors["Sensors & State (RGB Cameras, Joint/Gripper State, Prompt)"]
        Client["openpi-client (WebsocketClientPolicy + ActionChunkBroker)"]
        Controller["Robot Articulation Controller"]

        Scene --> Sensors
        Sensors --> Client
        Client -->|"Single-step action"| Controller
        Controller -->|"Joint targets"| Scene
    end

    subgraph Bridge["Network Bridge"]
        direction TB
        WS["WebSocket ws://host:8000 (msgpack_numpy)"]
    end

    subgraph OpenPi["π0.5 Policy Server (.venv-openpi / JAX or PyTorch)"]
        direction TB
        Server["serve_policy.py (WebsocketPolicyServer)"]
        Pre["Input Transforms (Resize, Normalize, Tokenize Prompt & State)"]

        subgraph Pi05["π0.5 VLA Model (Pi0, pi05=True)"]
            direction TB
            SigLIP["SigLIP Vision Encoder (So400m/14)"]
            VLM["PaliGemma VLM Backbone (Gemma)"]
            Expert["Action Expert (Gemma + adaRMS, Flow Matching)"]

            SigLIP -->|"Visual tokens"| VLM
            VLM -->|"Prefix KV cache"| Expert
        end

        Post["Output Transforms (Unnormalize Action Chunk)"]

        Server --> Pre
        Pre -->|"RGB images"| SigLIP
        Pre -->|"Prompt + discrete state tokens"| VLM
        Expert -->|"Continuous action chunk"| Post
        Post --> Server
    end

    Client -->|"Obs: images, state, prompt"| WS
    WS -->|"Unpacked obs"| Server
    Server -->|"Packed action chunk"| WS
    WS -->|"Action chunk (H steps)"| Client
```
