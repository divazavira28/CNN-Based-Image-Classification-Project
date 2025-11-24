
# CNN Image Classification - Animal Dataset
## Tahapan
1. Import Library
2. Data Preparation
3. Data Preprocessing
4. Modeling
5. Training
6. Evaluation dan Visualization
7. Conversion (Keras, SavedModel, TFLite, TFJS)
8. Inference

## Hasil
- Akurasi Training: 92.10%
- Akurasi Testing: 90.60%
- Loss Training: 0.24
- Loss Testing: 0.29

## Format Model
| Format | Tujuan |
|---------|---------|
| `.keras` | Untuk retraining di Keras |
| `.pb` | Format SavedModel (TensorFlow) |
| `.tflite` | Untuk deployment mobile |
| `TensorFlow.js` | Untuk deployment web |
| `label.txt` | Daftar kelas hewan |

