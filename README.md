<h2>TensorFlow-FlexUNet-Image-Segmentation-Pretreat-MetsToBrain-T2W-MRI (2025/08/31)</h2>

This is the first experiment of Image Segmentation for Pretreat-MetsToBrain-T2W, 
 based on our 
 <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
<b>TensorFlowFlexUNet (TensorFlow Flexible UNet Image Segmentation Model for Multiclass)</b></a>
, and a 512x512 pixels 
<a href="https://drive.google.com/file/d/1FSPV_gpNjWiO_TzLeaGlaE8ohw1WjKJx/view?usp=sharing">
<b>Pretreat-MetsToBrain-T2W-PNG-ImageMask-Dataset.zip</b></a>.
which was derived by us from 
<br><br>
<a href="https://www.cancerimagingarchive.net/collection/pretreat-metstobrain-masks/">
Pretreat-MetsToBrain-Masks | A Large Open Access Dataset of Brain Metastasis 3D Segmentations on MRI 
with Clinical and Imaging Feature Information</a>, 

<br>
<br>

On the derivation of the PNG dataset, please refer to our repository  
<a href="https://github.com/sarah-antillia/Tensorflow-Image-Segmentation-Augmented-Pretreat-MetsToBrain-T2W-MRI">
Tensorflow-Image-Segmentation-Augmented-Pretreat-MetsToBrain-T2W-MRI
</a>.
<br>
<br>
As demonstrated in <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-STARE-Retinal-Vessel">
TensorFlow-FlexUNet-Image-Segmentation-STARE-Retinal-Vessel</a> ,
 our Multiclass TensorFlowFlexUNet, which uses categorized masks, can also be applied to 
single-class image segmentation models. 
This is because it inherently treats the background as one category and your single-class mask data as 
a second category. In essence, your single-class segmentation model will operate with two categorized classes within our Multiclass UNet framework.
<br>
<br>
<b>Acutual Image Segmentation for 512x512 pixels Pretreat-MetsToBrain-T2W images</b><br>

As shown below, the inferred masks predicted by our segmentation model trained on the 
PNG dataset appear similar to the ground truth masks.
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00273-000_1073.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00273-000_1073.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00273-000_1073.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00274-000_1109.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00274-000_1109.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00274-000_1109.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00277-000_1052.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00277-000_1052.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00277-000_1052.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1. Dataset Citation</h3>
The original dataset used here was obtained from 
<b><b>The Cancer Imaging Archive</b></b> 
<a href="https://www.cancerimagingarchive.net/collection/pretreat-metstobrain-masks/">
Pretreat-MetsToBrain-Masks | A Large Open Access Dataset of Brain Metastasis 3D Segmentations on MRI 
with Clinical and Imaging Feature Information
</a>.
<br>
<br>
<b>Citations & Data Usage Policy</b><br>
 Data Citation Required: Users must abide by the TCIA Data Usage Policy and Restrictions. 
 Attribution must include the following citation, including the Digital Object Identifier:<br>
<br>
<b>Data Citation</b><br>
Ramakrishnan, D., Jekel, L., Chadha, S., Janas, A., Moy, H., Maleki, N., Sala, M., Kaur, M., <br>
Petersen, G. C., Merkaj, S., von Reppert, M., Baid, U., Bakas, S., Kirsch, C., Davis, M., Bousabarah, K.,<br>
 Holler, W., Lin, M., Westerhoff, M., Aneja, S., Memon, F., Aboian, M. <br>
 (2023). A Large Open Access Dataset of Brain Metastasis 3D Segmentations on MRI with Clinical and Imaging <br>
 Feature Information (Version 1) [dataset]. <br>
 The Cancer Imaging Archive. DOI: https://doi.org/10.7937/6be1-r748<br>
 
<br>
<h3>
<a id="2">
2 Pretreat-MetsToBrain-T2W ImageMask Dataset
</a>
</h3>
 If you would like to train this Pretreat-MetsToBrain-T2W Segmentation model by yourself,
 please download the dataset from the google drive  
<a href="https://drive.google.com/file/d/1FSPV_gpNjWiO_TzLeaGlaE8ohw1WjKJx/view?usp=sharing">
Pretreat-MetsToBrain-T2W-PNG-ImageMask-Dataset.zip</a>.
<br>
, expand the downloaded ImageMaskDataset and put it under <b>./dataset</b> folder to be
<pre>
./dataset
└─Pretreat-MetsToBrain-T2W
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
On the derivation of this dataset, please refer to the following Python scripts.<br>
<li><a href="./generator/ImageMaskDatasetGenerator.py">ImageMaskDatasetGenerator.py</a></li>
<li><a href="./generator/split_master.py">split_master.py</a></li>
<br>
<br>
<b>Pretreat-MetsToBrain-T2W Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/Pretreat-MetsToBrain-T2W_Statistics.png" width="512" height="auto"><br>
<br>

As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br>
<br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3 Train TensorFlowFlexUNet Model
</h3>
 We trained Pretreat-MetsToBrain-T2W TensorFlowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters = 16 </b> and large <b>base_kernels = (9,9)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
;You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 512
image_height   = 512
image_channels = 3
num_classes    = 2

base_filters   = 16
base_kernels   = (9,9)
num_layers     = 8
dropout_rate   = 0.04
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a very small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and <a href="./src/dice_coef_multiclass.py">"dice_coef_multiclass"</a>.<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>

<b>RGB Color map</b><br>
rgb color map dict for Pretreat-MetsToBrain-T2W 1+1 classes.<br>
<pre>
[mask]
mask_file_format = ".png"
; RGB colors     Pretreat-MetsToBrain-T2W:white     
rgb_map = {(0,0,0):0,(255,255,255):1,}
</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback (EpochChangeInferencer.py) </a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 

<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 26,27,28)</b><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 53,54,55)</b><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was terminated at epoch 55.<br><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/train_console_output_at_epoch55.png" width="920" height="auto"><br>
<br>

<a href="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/eval/train_losses.png" width="520" height="auto"><br>

<br>

<h3>
4 Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W</b> folder,<br>
and run the following bat file to evaluate TensorFlowFlexUNet model for Pretreat-MetsToBrain-T2W.<br>
<pre>
./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer_aug.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/evaluate_console_output_at_epoch55.png" width="920" height="auto">
<br><br>

<a href="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to this Pretreat-MetsToBrain-T2W/test dataset was very low and dice_coef_multiclass 
very high as shown below.
<br>
<pre>
categorical_crossentropy,0.0058
dice_coef_multiclass,0.9975
</pre>
<br>

<h3>
5 Inference
</h3>
Please move <b>./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorFlowFlexUNet model for Pretreat-MetsToBrain-T2W.<br>
<pre>
./3.infer.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer_aug.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks of 512x512 pixels</b><br>
<table>
<tr>
<th>Image</th>
<th>Mask (ground_truth)</th>
<th>Inferred-mask</th>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00273-000_1081.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00273-000_1081.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00273-000_1081.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00274-000_1108.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00274-000_1108.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00274-000_1108.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00275-000_1118.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00275-000_1118.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00275-000_1118.png" width="320" height="auto"></td>
</tr>



<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00276-000_1044.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00276-000_1044.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00276-000_1044.png" width="320" height="auto"></td>
</tr>



<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00277-000_1052.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00277-000_1052.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00277-000_1052.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/images/BraTS-MET-00278-000_1067.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test/masks/BraTS-MET-00278-000_1067.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pretreat-MetsToBrain-T2W/mini_test_output/BraTS-MET-00278-000_1067.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>


<h3>
References
</h3>
<b>1. A Large Open Access Dataset of Brain Metastasis 3D Segmentations on MRI with Clinical and Imaging
 Feature Information </b><br>

Ramakrishnan, D., Jekel, L., Chadha, S., Janas, A., Moy, H., Maleki, N., Sala, M., Kaur, M., <br>
Petersen, G. C., Merkaj, S., von Reppert, M., Baid, U., Bakas, S., Kirsch, C., Davis, M., Bousabarah, K.,<br>
 Holler, W., Lin, M., Westerhoff, M., Aneja, S., Memon, F., Aboian, M. <br>
 The Cancer Imaging Archive. <br>
 DOI: <a href="https://doi.org/10.7937/6be1-r748">https://doi.org/10.7937/6be1-r748</a><br>
<a href="https://www.cancerimagingarchive.net/collection/pretreat-metstobrain-masks/">
https://www.cancerimagingarchive.net/collection/pretreat-metstobrain-masks/
<br>
<br>

<b>2. Tensorflow-Image-Segmentation-Augmented-Pretreat-MetsToBrain-T2W-MRI</b><br>
Toshiyuki Arai @antillia.com<br>
<a href="https://github.com/sarah-antillia/Tensorflow-Image-Segmentation-Augmented-Pretreat-MetsToBrain-T2W-MRI">
https://github.com/sarah-antillia/Tensorflow-Image-Segmentation-Augmented-Pretreat-MetsToBrain-T2W-MRI
</a>
<br>


