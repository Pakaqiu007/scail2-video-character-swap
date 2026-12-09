# Tested configuration

ComfyUI 0.47.0 with native SAM3_VideoTrack, SCAIL2ColoredMask and WanSCAILToVideo and NVFP4-capable PyTorch. Check node availability via /object_info. Quantization support depends on hardware and installed software.

| Component | File | models subdirectory |
| --- | --- | --- |
| SCAIL-2 | wan2.1_14B_SCAIL_2_nvfp4_mxpf8_mix.safetensors | diffusion_models |
| SAM 3.1 | sam3.1_multiplex_fp16.safetensors | checkpoints |
| Text encoder | umt5_xxl_fp8_e4m3fn_scaled.safetensors | text_encoders |
| Image encoder | clip_vision_h.safetensors | clip_vision |
| VAE | wan_2.1_vae.safetensors | vae |
| DPO LoRA | wan2.1_SCAIL_2_DPO_lora_bf16.safetensors | loras |
| Acceleration | lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors | loras |

SCAIL-2 and DPO are at https://huggingface.co/Comfy-Org/SCAIL-2. SAM 3.1 is at https://huggingface.co/Comfy-Org/sam3.1. Wan components are at https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged and the acceleration LoRA at https://huggingface.co/Kijai/WanVideo_comfy. Follow upstream licenses and access terms. Verify downloaded sizes and hashes.

The pilot used shift 5, Euler, simple scheduler, CFG 1, six steps, DPO strength 1, LightX2V strength 0.8 and tiled VAE decode 320/64 spatial, 32/8 temporal. Adjust for memory. Offloading needs significant system RAM.

Preprocessing saves numbered PNG masks. Encode the driving masks losslessly at the source frame count, dimensions and frame rate, for example FFV1 MKV. Use the matching reference mask from the same run. Lossy H.264 can alter identity colors.
