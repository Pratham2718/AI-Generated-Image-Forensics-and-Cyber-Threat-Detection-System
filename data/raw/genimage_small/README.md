---
license: mit
configs:
  - config_name: "adm"
    data_base_reader: imagefolder
    data_files:
      - split: "train"
        path:
          - "adm/ai/**"
  - config_name: "stable_diffusion"
    data_base_reader: imagefolder
    data_files:
      - split: "train"
        path:
          - "stable_diffusion_v_1_5/ai/**"
  - config_name: "wukong"
    data_base_reader: imagefolder
    data_files:
      - split: "train"
        path:
          - "wukong/ai/**"
  - config_name: "nature"
    data_base_reader: imagefolder
    data_files:
      - split: "train"
        path:
        - "adm/nature/**"

          
---
