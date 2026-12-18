https://drive.google.com/file/d/1zIQSSLUJmu2tarBdLOZkqY-ohF29Wyvw/view?usp=sharing


https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/main/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf?download=true
https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/main/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf?download=true
https://lmstudio.ai/
https://opencode.ai/





| Component        | Recommendation         |
| ---------------- | ---------------------- |
| Model            | Qwen4-35B-A3B          |
| Quantization     | UD-IQ4_XS              |
| GPU              | RTX 4090 24GB          |
| System RAM       | 64GB preferred         |
| Inference engine | llama.cpp or LM Studio |
| Context          | 128K initially         |
| KV cache         | Q8_0                   |
| Flash Attention  | Enabled                |
| CPU offloading   | Enabled as needed      |
| Coding agent     | OpenCode or Cline      |


D:\LocalAI\llama\
├── llama-server.exe
├── llama-cli.exe
├── llama-bench.exe
├── llama.dll
├── ggml.dll
├── ggml-cuda.dll
├── ggml-base.dll
├── cudart64_12.dll
├── cublas64_12.dll
├── cublasLt64_12.dll
└── Other DLL files

D:\LocalAI\
├── llama\
│   ├── llama-server.exe
│   ├── llama-cli.exe
│   ├── llama-bench.exe
│   └── *.dll
│
├── models\
│   └── Qwen4\
│       ├── Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
│       └── Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf
│
├── opencode\
│   └── opencode.exe
│
├── scripts\
│   ├── start-server.bat
│   └── start-agent.bat
│
└── projects\
