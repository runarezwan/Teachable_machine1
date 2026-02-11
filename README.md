# Teachable_machine1
Supervised Learning
To create an effective README for your Teachable Machine project, I have structured this template to include a description of your model, instructions on how to run it, and the necessary code snippets for GitHub.

Since I cannot see the specific classes (labels) inside your model `r_DzjcUqk` (e.g., whether it detects "Cats vs Dogs" or "Mask vs No Mask"), **be sure to fill in the bracketed information `[...]` below.**

---
fdh
# [Project Name] - Teachable Machine Model

This repository contains a custom machine learning model trained using **Google Teachable Machine**. The model is designed to recognize and classify [insert what it detects, e.g., hand gestures / objects / poses] via a webcam.

## 🔗 Model Link

You can view and test the model directly here:
[https://teachablemachine.withgoogle.com/models/r_DzjcUqk/](https://teachablemachine.withgoogle.com/models/r_DzjcUqk/)

## 🚀 Features

* **Real-time Classification:** Works directly in the browser using your webcam.
* **TensorFlow.js:** Powered by Google's open-source machine learning library.
* **Lightweight:** Runs entirely on the client side (no server required).

## 🛠 How to Use

### 1. Web Integration (HTML/JavaScript)

To use this model in your own website, include the following code in your `index.html` file.

```html
<div>Teachable Machine Image Model</div>
<button type="button" onclick="init()">Start</button>
<div id="webcam-container"></div>
<div id="label-container"></div>

<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js"></script>
<script type="text/javascript">
    // More API functions here:
    // https://github.com/googlecreativelab/teachablemachine-community/tree/master/libraries/image

    // the link to your model provided by Teachable Machine export panel
    const URL = "https://teachablemachine.withgoogle.com/models/r_DzjcUqk/";

    let model, webcam, labelContainer, maxPredictions;

    // Load the image model and setup the webcam
    async function init() {
        const modelURL = URL + "model.json";
        const metadataURL = URL + "metadata.json";

        model = await tmImage.load(modelURL, metadataURL);
        maxPredictions = model.getTotalClasses();

        // Convenience function to setup a webcam
        const flip = true; // whether to flip the webcam
        webcam = new tmImage.Webcam(200, 200, flip); // width, height, flip
        await webcam.setup(); // request access to the webcam
        await webcam.play();
        window.requestAnimationFrame(loop);

        // append elements to the DOM
        document.getElementById("webcam-container").appendChild(webcam.canvas);
        labelContainer = document.getElementById("label-container");
        for (let i = 0; i < maxPredictions; i++) { // and class labels
            labelContainer.appendChild(document.createElement("div"));
        }
    }

    async function loop() {
        webcam.update(); // update the webcam frame
        await predict();
        window.requestAnimationFrame(loop);
    }

    // run the webcam image through the image model
    async function predict() {
        const prediction = await model.predict(webcam.canvas);
        for (let i = 0; i < maxPredictions; i++) {
            const classPrediction =
                prediction[i].className + ": " + prediction[i].probability.toFixed(2);
            labelContainer.childNodes[i].innerHTML = classPrediction;
        }
    }
</script>

```

### 2. Running Locally

1. Clone this repository.
2. Create an `index.html` file and paste the code above.
3. Open the file in a modern browser (Chrome, Firefox, or Edge).
4. Click **Start** and allow webcam access.

## 📊 Model Details

* **Model Type:** [Image / Pose / Audio]
* **Classes:**
* `Class 1`: [Label Name]
* `Class 2`: [Label Name]
* `Class 3`: [Label Name]


* **Training Tool:** Google Teachable Machine

## 📜 License

This project is open-source and available under the [MIT License](https://www.google.com/search?q=LICENSE).

---

*Created with ❤️ using [Teachable Machine*](https://teachablemachine.withgoogle.com/)
