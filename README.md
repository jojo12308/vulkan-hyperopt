# 🚀 Vulkan HyperOpt Mod - Minecraft 1.21.11

**Extreme Graphics Optimization with Vulkan Backend & Frame Generation (2x FPS)**

## ⚡ Key Features

- **Vulkan Backend** - Sostituisci OpenGL con un backend Vulkan iper-ottimizzato per massima performance
- **Frame Generation** - Generazione fotogrammi con algoritmo Farneback optical flow (2x FPS)
- **Multi-threaded Command Buffer Recording** - Elimina il collo di bottiglia del single-thread di Minecraft
- **GPU-driven Rendering** - Occlusion Culling e Indirect Drawing direttamente sulla GPU
- **Vulkan Memory Allocator (VMA)** - Gestione efficiente della memoria con zero stuttering
- **Bindless Textures** - Rendering ad alte prestazioni senza overhead di binding

## 🎮 System Requirements

### Minimum
- **GPU**: 6GB VRAM (NVIDIA GTX 1650 / AMD RX 560)
- **CPU**: Quad-core Intel Core i5 / AMD Ryzen 5
- **RAM**: 8GB minimum, 16GB recommended
- **OS**: Windows 10/11, Linux

### Recommended
- **GPU**: 8GB+ VRAM (NVIDIA RTX 3060 / AMD RX 6700 XT)
- **CPU**: Hexa-core Intel Core i7 / AMD Ryzen 7
- **RAM**: 16GB minimum
- **VRAM Overhead**: +2GB quando Frame Generation è ON

## 📦 Installation

### Prerequisites
1. Installare [Java 21](https://www.oracle.com/java/technologies/downloads/) (LTS)
2. Scaricare [Fabric Installer](https://fabricmc.net/use/installer)
3. Scaricare le [Dependencies](https://files.flaxbeard.dev/fabric-installer.html?file=v1&name=Fabric%20API)

### Step-by-Step

1. **Extract Fabric Installer** e `vulcan_hyperopt.jar` dalla directory di Minecraft
2. Esegui `java -jar vulcan_hyperopt.jar installer.jar`
3. In Minecraft, apri **Options → Video Settings → Vulkan HyperOpt Tab**
4. Configura le opzioni e avvia il gioco!

### Build from Source
```bash
# Clone repo
git clone https://github.com/jojo12308/vulkan-hyperopt.git
cd vulkan-hyperopt

# Compile with Fabric Loom/Gradle
./gradlew build -x test

# Run local dev server
java -cp build/libs/*:build/classes/java/main -Dfabric_loader_path=... com.vulkan.hyperopt.VulkanHyperOptClient
```

## ⚙️ Configuration Options (In-Game Menu)

### Frame Generation
- **Toggle**: ON/OFF (+2GB VRAM overhead)
- **Present Mode**: V-Sync / Mailbox / Immediate
  - *V-Sync*: Stabile, zero screen tearing
  - *Mailbox*: Minima latenza, mailbox queue
  - *Immediate*: Massima FPS teorici

### Advanced Options
- **GPU Occlusion Culling**: Abilita culling frustum/occlusion sulla GPU
- **Async Chunk Meshing**: Generazione mesh chunk asincrona
- **Render Thread Count**: Multi-thread command buffer (1-max CPU cores)

## 🛠 Technical Architecture

```
VkInstance → VkPhysicalDevice → VkDevice 
    ↓
[Graphics Queue + Compute Queue] → VMA Allocator
    ↓
Multi-threaded CBF Pool → Swapchain (VK_PRESENT_MODE_MAILBOX_KHR)
    ↓
FrameGen Pipeline + Occlusion Queries → GPU-driven Rendering
```

## ⚠️ Important Warnings

- **VRAM Overhead**: Frame Generation richiede **+2GB VRAM** aggiuntivi
- **Minimum VRAM**: 6GB richiesti, 8GB+ raccomandati
- **Not compatible** con shader modificativi o texture pack pesanti

## 📜 License

MIT License - See [LICENSE](LICENSE) for details

---

**Version**: 1.0.0 | **Minecraft**: 1.21.11 | **Java**: 21 | **Vulkan**: 1.3
