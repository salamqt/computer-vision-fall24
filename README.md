# Computer Vision / Deep Learning Class Labs — Fall 2024

Solutions to the Computer Vision and Deep Learning labs midterm, and endterm
assignments from Fall 2024. Each notebook is self-contained: a #task
markdown cell states the assignment, followed by sections for dataset
loading, preprocessing, model definition, training and evaluation.

## Labs

| Lab | Topic | Approach |
| --- | ----- | -------- |
| [1](lab1.ipynb) | Boston Housing Price Prediction<br>Diabetes Prediction | Linear regression and a logistic-regression MLP in PyTorch, compared against Random Forest and SVM baselines |
| [2](lab2.ipynb) | Image Thresholding / Binarization | Ridler-Calvard (ISODATA) and Otsu's method implemented from scratch |
| [3](lab3.ipynb) | Lung Segmentation | U-Net with a ResNet-50 encoder, Dice loss, on chest X-ray masks |
| [4](lab4.ipynb) | OCR on Synthetic EMNIST Sequences | CRNN (CNN + GRU) trained with CTC loss for left-to-right digit sequence recognition |
| [5](lab5.ipynb) | Simple Face Recognition | MTCNN face detection + FaceNet embeddings, grouped with agglomerative clustering, visualized with PCA |
| [6](lab6.ipynb) | Fish Species Classification | Custom CNN trained from scratch on the Large-Scale Fish Dataset |
| [7](lab7.ipynb) | Ants vs. Bees (Transfer Learning) | AlexNet and VGG16 fine-tuned on top of frozen ImageNet features; each backbone trains with its own optimizer so one model's updates can't leak into the other's weights |
| [8](lab8.ipynb) | Pedestrian Instance Segmentation | Pretrained Mask R-CNN evaluated on PennFudanPed; mean Average Precision implemented from scratch with NumPy over the full evaluation set |
| [9](lab9.ipynb) | Genetic Algorithm (Max-Ones) | Roulette-wheel and tournament selection compared against multi-point and single-point crossover, with elitism so the best solution found never regresses |
| [10](lab10.ipynb) | Image Denoising Autoencoder | Convolutional encoder/decoder trained to remove Gaussian noise from Beans leaf images; inputs are scaled to `[0, 1]` to match the decoder's `Sigmoid` output |
| [11](lab11.ipynb) | Anomaly Detection via Reconstruction Error | Autoencoder trained only on healthy leaves; diseased leaves are flagged when reconstruction error exceeds a threshold |

## Midterm

| # | Topic | Approach |
| --- | ----- | -------- |
| [1](midterm1.ipynb) | Beans Classification | CNN trained from scratch, plus a from-scratch NumPy Gaussian noise filter; evaluated on the dataset's actual held-out test split |

## Endterm

| # | Topic | Approach |
| --- | ----- | -------- |
| [1](endterm1.ipynb) | Fish Segmentation | U-Net (with skip connections) for binary mask segmentation, trained with Dice loss and augmentation |
| [2](endterm2.ipynb) | DCGAN on MNIST | Generator/discriminator adversarial training to synthesize MNIST digits |
