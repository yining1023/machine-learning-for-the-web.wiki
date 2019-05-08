# Homework:
- Watch these Videos: 
  - [A Beginner's Guide to Machine Learning with ml5.js](https://youtu.be/jmznx0Q1fP0) 
  - [Training Style Transfer and LSTM models with Spell](https://youtu.be/ggBOAPtFjYU)

- Coding:
  - Work on your final project, add you experiment link or blog below.
  - Or Train your own style transfer model and run the model in the browser with ml5.js
  - Or use Runway's Adaptive-Style-Transfer, Arbitrary-Image-Stylization model to send images to your p5 sketch
  - Or train any other models ([LSTM](https://github.com/ml5js/training-lstm), [Word2Vec](https://github.com/ml5js/training-word2vec)), run the model in the browser.
  - Publish your project on github or your own blog, or record a video and put it on your blog. Add your project  link below.

## Some issues you might have when training the model with spell
- During [step 1](https://github.com/yining1023/styleTransfer_spell#1-preparing-your-environment) preparing your environment, after you add your style image to the `style` folder, you need to commit the changes to git, so the remote spell machine can get access to your changes. 
  ```
  $ git add images ckpt
  $ git commit -m "Added required folders and images"
  ```
- When you are on [step 3](https://github.com/yining1023/styleTransfer_spell#3-training-with-stylepy) Training with style.py, you need to choose a GPU machine type, CPU machine wouldn't work.
  ```
  --machine-type V100 OR --machine-type K80
  ```

- On [step 4](https://github.com/yining1023/styleTransfer_spell#4-converting-model-to-ml5js) Converting model to ml5js, you need to install tensorflow on your local computer. See more instruction [here](https://www.tensorflow.org/install/pip). Or you can run these command on spell, so you don't need to install tensorflow locally, after you are done, `spell cp` your model back to your local computer.


# See demos live
- [Style Transfer on one image](https://yining1023.github.io/machine-learning-for-the-web/week4-styleTransfer/styleTransfer-ml5/StyleTransfer_Image/)
- [Style Transfer on webcam images](https://yining1023.github.io/machine-learning-for-the-web/week4-styleTransfer/styleTransfer-ml5/StyleTransfer_Video/)

# Resource:
- [Training a style transfer model with on Spell, github](https://github.com/yining1023/styleTransfer_spell)
- [Training a style transfer model with on Spell, video](https://youtu.be/STHRNIJc-vI)
- [Introduction to Spell (for Machine Learning in the Cloud)](https://youtu.be/ggBOAPtFjYU)
- [Text Generation with LSTM and Spell](https://youtu.be/xfuVcfwtEyw)
- [Training LSTM from ml5.js](https://github.com/ml5js/training-lstm)
- [What is word2vec](https://youtu.be/LSS_bos_TPI?list=PLRqwX-V7Uu6aQ0oh9nH8c6U1j9gCg-GdF)
- [Training word2vec](https://github.com/ml5js/training-word2vec)

# Questions?
- [Colab](https://colab.research.google.com/), [First Steps with TensorFlow](https://colab.research.google.com/notebooks/mlcc/first_steps_with_tensor_flow.ipynb) from ML Crash Course.
- [Observable](https://beta.observablehq.com/), [An Interactive Introduction to TensorFlow.js in Observable](https://beta.observablehq.com/@zaidalyafeai/an-intractive-introduction-to-tensorflow-js)
* add your question here

# Add your name / link to your assignment below
- August, [Meow Wolf Style Transfer Webcam](https://augustluhrs.art/itp/blog/ml4web/meowwolf), Fast Style Transfer webcam trained on an image from Meow Wolf
- Suzanne, [Balloon Style Transfer Webcam](https://medium.com/@sl7211/balloon-style-transfer-9b5d54ba2a20), Style Transfer 
- Louise, [Runway for visuals](http://itp.louiselessel.com/2019/05/images-from-text-for-warm-canopy/), AttnGAN spoken words to text to image - though I am having issues with p5.speech recognition!