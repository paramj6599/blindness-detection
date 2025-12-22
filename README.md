# Blindness-Detection

The dataset I have worked on is a part of an online Kaggle competition- APTOS 2019 Blindness Detection.

The goal of this competition is to detect blindness before it happens, organized by APTOS, data taken from Aravind Eye Hospitals from my country, India. In this synchronous Kernels-only competition, you’ll build a machine learning model to speed up disease detection. You’ll work with thousands of images collected in rural areas to help identify diabetic retinopathy automatically. If successful, you will not only help to prevent lifelong blindness, but these models may be used to detect other sorts of diseases in the future, like glaucoma and macular degeneration.This blog post is meant to provide a good starting point and insights for those who use PyTorch for training and fine-tuning your models.

Dataset Description
train.csv — the training labels
test.csv — the test set (you must predict the diagnosis value for these variables)
sample_submission.csv — a sample submission file in the correct format
train.zip — the training set images
test.zip — the public test set images
train.csv consists of 3,662 retinal images taken using fundus photography under a variety of imaging conditions.

A clinician has rated each image for the severity of diabetic retinopathy on a scale of 0 to 4:

0 — No DR

1 — Mild

2 — Moderate

3 — Severe

4 — Proliferative DR

Evaluation Metric
Submissions are scored based on the quadratic weighted kappa, which measures the agreement between two ratings. This metric typically varies from 0 (random agreement between raters) to 1 (complete agreement between raters). In the event that there is less agreement between the raters than expected by chance, this metric may go below 0. The quadratic weighted kappa is calculated between the scores assigned by the human rater and the predicted scores.



Conclusion
The major reason for choosing to work on this dataset was to get hands-on experience in working with PyTorch on image classification.

Using many layered approach, trying out different model architectures, changing the hyperparameters(learning rate, batch size, number of epochs),using GPUs for training larger datasets has helped me understand multi-class image classification in a better way and even increase the accuracy(kappa score)

I have worked on this dataset as a part of Jovian.ml’s course ‘Deep Learning with PyTorch: Zero to GANs’ and it has helped me learn the basic concepts related to deep learning and PyTorch in a very fluid way.

If you want to learn more about Deep Learning, PyTorch and related topics, I highly recommend you go to follow Jovian.ml and freecodecamp.org, to learn more specially in YouTube videos or Courses.

References
https://jovian.ml/aakashns
https://www.kaggle.com/basu369victor/pytorch-tutorial-the-classification
3. https://pytorch.org/docs/stable/torchvision/models.html
The dataset I have worked on is a part of an online Kaggle competition- APTOS 2019 Blindness Detection.
The goal of this competition is to detect blindness before it happens, organized by APTOS, data taken from Aravind Eye Hospitals here, in my home country India. In this synchronous Kernels-only competition, you’ll build a machine learning model to speed up disease detection. You’ll work with thousands of images collected in rural areas to help identify diabetic retinopathy automatically. If successful, you will not only help to prevent lifelong blindness, but these models may be used to detect other sorts of diseases in the future, like glaucoma and macular degeneration.This blog post is meant to provide a good starting point and insights for those who use PyTorch for training and fine-tuning your models.
