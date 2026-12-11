# DenseTNT-Intent Weights

Unofficial mirror of the pretrained model weights released with
[sancarlim/densetnt-intent](https://github.com/sancarlim/densetnt-intent), the
code for **DenseTNT-Intent** (Section V) in *Towards Trustworthy Multi-Modal
Motion Prediction: Evaluation and Interpretability* (arXiv:2210.16144).

## Contents

| File | Size | SHA256 |
| --- | --- | --- |
| [`model.16.bin`](https://raw.githubusercontent.com/zzzz23792364/DenseTNT-Intent-weights/main/model.16.bin) | 4,275,561 bytes (4.1 MB) | `2a344ba42666b8c41513db11c4f3466aedca89465a6d641474412e09f3ba0fba` |

## Usage

Follow the upstream repository for environment setup. Place the weight file at:

```text
<repo>/models.densetnt.12m/model_save/model.16.bin
```

Then run the evaluation command from the upstream README:

```bash
OUTPUT_DIR=models.densetnt.12m; \
MODEL_PATH=models.densetnt.12m/model_save/model.16.bin; \
GPU_NUM=8; \
python src/run.py --argoverse --future_frame_num 30 \
  --do_eval --data_dir_for_val val/data/ --output_dir ${OUTPUT_DIR} \
  --log_dir log/dir/ --hidden_size 128 --eval_batch_size 64 --use_map \
  --core_num 16 --use_centerline --mode_num 12 --distributed_training ${GPU_NUM} \
  --other_params \
    clustering semantic_lane direction l1_loss \
    goals_2D enhance_global_graph subdivide goal_scoring laneGCN point_sub_graph \
    lane_scoring complete_traj complete_traj-3 \
    --eval_params optimization MRminFDE cnt_sample=9 opti_time=0.1 mask_lanes p=0.2
```

## Download

```sh
curl -L -O https://raw.githubusercontent.com/zzzz23792364/DenseTNT-Intent-weights/main/model.16.bin
```

Or clone the repository (the file is small enough to be tracked directly):

```sh
git clone https://github.com/zzzz23792364/DenseTNT-Intent-weights.git
```

Verify the download:

```sh
sha256sum -c model.16.bin.sha256
```

## Provenance

- Original source: Google Drive link published in the
  [upstream README](https://github.com/sancarlim/densetnt-intent),
  file `model.16.bin`.
- The file is mirrored unmodified. The SHA256 above was computed after download.
- `model.16.bin` is a PyTorch pickle archive: `torch.load` may execute arbitrary
  code, so only load checkpoints from sources you trust.
- The upstream repositories (`sancarlim/densetnt-intent` and
  `Tsinghua-MARS-Lab/DenseTNT`) do not include a LICENSE file. These weights are
  mirrored here for research convenience; please contact the authors for
  redistribution terms.

## Citation

```bibtex
@misc{MPCarrasco2022,
  doi = {10.48550/ARXIV.2210.16144},
  url = {https://arxiv.org/abs/2210.16144},
  author = {Carrasco Limeros, Sandra and Majchrowska, Sylwia and
            Johnander, Joakim and Petersson, Christoffer and
            Sotelo, Miguel \'Angel and Llorca, David Fern\'andez},
  title = {Towards Trustworthy Multi-Modal Motion Prediction: Evaluation and Interpretability},
  publisher = {arXiv},
  year = {2022}
}
```
