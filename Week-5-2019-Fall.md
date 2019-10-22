# Homework:
- Watch these Videos:
  - [Training Style Transfer with Spell](https://youtu.be/ggBOAPtFjYU)

- Coding:
  - Train your own fast style transfer model and run the model in the browser with ml5.js
  - Or use any of the [pre-trained Style Transfer models](https://github.com/ml5js/ml5-data-and-models/tree/master/models/style-transfer) to create a new sketch
  - Publish your project on GitHub or your own blog, or record a video and put it on your blog. Add your project  link below.

## Some issues you might have when training the model with spell
- During [step 1](https://github.com/yining1023/styleTransfer_spell#1-preparing-your-environment) preparing your environment, after you add your style image to the `style` folder, you need to commit the changes to git, so the remote spell machine can get access to your changes. 
  ```
  $ git add images ckpt
  $ git commit -m "Added required folders and images"
  ```
- When you are on [step 3](https://github.com/yining1023/styleTransfer_spell#3-training-with-stylepy) Training with style.py, you need to choose a GPU machine type, CPU machine wouldn't work.
  ```
  --machine-type k80
  ```

- On [step 4](https://github.com/yining1023/styleTransfer_spell#4-converting-model-to-ml5js) Converting the model to ml5js, you need to install TensorFlow on your local computer. See more instruction [here](https://www.tensorflow.org/install/pip). Or you can run these commands on Spell, so you don't need to install TensorFlow locally, after you are done, `spell cp` your model back to your local computer.

- Remember to replace things like 'YOUR_RUN_NUMBER', 'YOUR_FOLDER_NAME', 'YOUR_STYLE_IMAGE_NAME' to your own number and names.


# See demos live
- [Style Transfer on one image](https://yining1023.github.io/machine-learning-for-the-web/week5-styleTransfer/styleTransfer-ml5/StyleTransfer_Image/)
- [Style Transfer on webcam images](https://yining1023.github.io/machine-learning-for-the-web/week5-styleTransfer/styleTransfer-ml5/StyleTransfer_Video/)

# Resource:
- [Training a style transfer model with on Spell, github](https://github.com/yining1023/styleTransfer_spell)
- [Training a style transfer model with on Spell, video](https://youtu.be/STHRNIJc-vI)
- [Introduction to Spell (for Machine Learning in the Cloud)](https://youtu.be/ggBOAPtFjYU)

# Questions?
* add your question here

# Add your name / link to your assignment below
- Andrew Lee, [demo](https://vndrewlee.github.io/ml4w-05-styletransfer/demo)
- Rebecca Zhou, [Kandinsky-style video](https://rebeccazhou666.github.io/Week5HW_StyleTransfer/)
- Vibert Thio, [demo](https://wave-style-transfer.glitch.me/)
- Abi Muñoz, [demo](https://abimunoz.github.io/styleTransfer-spell/)
- Cara Neel, [demo](https://caraneel.github.io/chuck-close-style-transfer/)
- Atharva Patil, [Roar of our Stars](https://atharvapatil.github.io/doctor-who-style/)