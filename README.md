# Final Project – Emotion Detector: Submission Guide & Template

## Assignment Overview
- **Assignment Type:** Graded
- **Time Limit:** Unlimited (Estimated Time: 60 minutes)
- **Passing Grade:** 75% (12 out of 16 points)
- **Role:** Software Engineer developing an AI-based web application using Python, Flask, and the Watson NLP library.

---

## Pre-Submission Checklist
Before submitting your assignment, verify you have collected the following artifacts:
- [ ] Public GitHub Repository URL (`oaqjp-final-project-emb-ai`)
- [ ] `README.md` updated with `"Final project"`
- [ ] `emotion_detection.py` (Tasks 2, 3, and 7)
- [ ] `__init__.py` inside `EmotionDetection` package (Task 4)
- [ ] `test_emotion_detection.py` (Task 5)
- [ ] `server.py` (Tasks 6, 7, and 8)
- [ ] Screenshot `6b_deployment_test.png` (Task 6)
- [ ] Screenshot `7c_error_handling_interface.png` (Task 7)
- [ ] Terminal outputs for Tasks 2, 3, 4, 5, and 8 (`pylint` 10/10 score)

---

## Task-by-Task Submission Template & Reference Implementation

### Task 1: Submit the GitHub repository URL (1 Point)
**Requirement:** Submit the public GitHub repository URL of the `README.md` file containing `"Final project"` in a repository named `oaqjp-final-project-emb-ai`.

* **Submission URL Format:**
  ```text
  https://github.com/<your-github-username>/oaqjp-final-project-emb-ai/blob/main/README.md
  ```

---

### Task 2: Create an emotion detection application using the Watson NLP library (2 Points)

#### Activity 1: `emotion_detection.py` initial code (1 Point)
```python
import requests

def emotion_detector(text_to_analyse):
    url = 'https://sn-watson-emotion.labs.skills.network/v1/watson.runtime.nlp.v1/NlpService/EmotionPredict'
    myobj = { "raw_document": { "text": text_to_analyse } }
    header = {"grpc-metadata-mm-model-id": "emotion_aggregated-workflow_lang_en_stock"}
    response = requests.post(url, json=myobj, headers=header)
    return response.text
```

#### Activity 2: Terminal output showing import and test without errors (1 Point)
*Run in Python shell:*
```bash
python3 -c 'from emotion_detection import emotion_detector; print(emotion_detector("I love this new technology."))'
```
*Paste your terminal output below:*
```text
[Paste your terminal output here]
```

---

### Task 3: Format the output of the application (2 Points)

#### Activity 1: Updated `emotion_detection.py` with formatted JSON output (1 Point)
```python
import json
import requests

def emotion_detector(text_to_analyse):
    url = 'https://sn-watson-emotion.labs.skills.network/v1/watson.runtime.nlp.v1/NlpService/EmotionPredict'
    myobj = { "raw_document": { "text": text_to_analyse } }
    header = {"grpc-metadata-mm-model-id": "emotion_aggregated-workflow_lang_en_stock"}
    response = requests.post(url, json=myobj, headers=header)
    
    formatted_response = json.loads(response.text)
    emotions = formatted_response['emotionPredictions'][0]['emotion']
    
    anger_score = emotions['anger']
    disgust_score = emotions['disgust']
    fear_score = emotions['fear']
    joy_score = emotions['joy']
    sadness_score = emotions['sadness']
    
    dominant_emotion = max(emotions, key=emotions.get)
    
    return {
        'anger': anger_score,
        'disgust': disgust_score,
        'fear': fear_score,
        'joy': joy_score,
        'sadness': sadness_score,
        'dominant_emotion': dominant_emotion
    }
```

#### Activity 2: Terminal output showing accurate output format (1 Point)
*Run in Python shell:*
```bash
python3 -c 'from emotion_detection import emotion_detector; print(emotion_detector("I am so happy I am doing this."))'
```
*Paste your terminal output below:*
```text
[Paste your formatted dictionary terminal output here]
```

---

### Task 4: Validate the `EmotionDetection` package (2 Points)

#### Activity 1: GitHub URL of `__init__.py` (1 Point)
*Ensure `EmotionDetection/__init__.py` contains:*
```python
from . import emotion_detection
```
* **Submission URL Format:**
  ```text
  https://github.com/<your-github-username>/oaqjp-final-project-emb-ai/blob/main/EmotionDetection/__init__.py
  ```

#### Activity 2: Terminal output validating package import (1 Point)
*Run in Python shell:*
```bash
python3 -c 'from EmotionDetection.emotion_detection import emotion_detector; print(emotion_detector("I hate working long hours."))'
```
*Paste your terminal output below:*
```text
[Paste your terminal output here]
```

---

### Task 5: Run unit tests on your application (2 Points)

#### Activity 1: `test_emotion_detection.py` code (1 Point)
```python
import unittest
from EmotionDetection.emotion_detection import emotion_detector

class TestEmotionDetector(unittest.TestCase):
    def test_emotion_detector(self):
        result_1 = emotion_detector('I am glad this happened')
        self.assertEqual(result_1['dominant_emotion'], 'joy')
        
        result_2 = emotion_detector('I am really mad about this')
        self.assertEqual(result_2['dominant_emotion'], 'anger')
        
        result_3 = emotion_detector('I feel disgusted just hearing about this')
        self.assertEqual(result_3['dominant_emotion'], 'disgust')
        
        result_4 = emotion_detector('I am so sad about this')
        self.assertEqual(result_4['dominant_emotion'], 'sadness')
        
        result_5 = emotion_detector('I am really afraid that this will happen')
        self.assertEqual(result_5['dominant_emotion'], 'fear')

if __name__ == '__main__':
    unittest.main()
```

#### Activity 2: Terminal output showing all unit tests passed (1 Point)
*Run in terminal:*
```bash
python3 test_emotion_detection.py
```
*Paste your terminal output below:*
```text
[Paste Ran 1 test ... OK output here]
```

---

### Task 6: Web deployment of the application using Flask (2 Points)

#### Activity 1: Initial `server.py` code (1 Point)
```python
from flask import Flask, render_template, request
from EmotionDetection.emotion_detection import emotion_detector

app = Flask("Emotion Detector")

@app.route("/emotionDetector")
def sent_detector():
    text_to_analyze = request.args.get('textToAnalyze')
    response = emotion_detector(text_to_analyze)
    anger = response['anger']
    disgust = response['disgust']
    fear = response['fear']
    joy = response['joy']
    sadness = response['sadness']
    dominant_emotion = response['dominant_emotion']
    
    return (
        f"For the given statement, the system response is 'anger': {anger}, "
        f"'disgust': {disgust}, 'fear': {fear}, 'joy': {joy} and 'sadness': {sadness}. "
        f"The dominant emotion is {dominant_emotion}."
    )

@app.route("/")
def render_index_page():
    return render_template('index.html')

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

#### Activity 2: Screenshot Upload (1 Point)
- **File Name:** `6b_deployment_test.png`
- **Action:** Capture the browser running `localhost:5000` showing the response for `"I think I am having fun"`.

---

### Task 7: Incorporate error handling (3 Points)

#### Activity 1: Updated `emotion_detection.py` handling status code 400 (1 Point)
```python
import json
import requests

def emotion_detector(text_to_analyse):
    url = 'https://sn-watson-emotion.labs.skills.network/v1/watson.runtime.nlp.v1/NlpService/EmotionPredict'
    myobj = { "raw_document": { "text": text_to_analyse } }
    header = {"grpc-metadata-mm-model-id": "emotion_aggregated-workflow_lang_en_stock"}
    response = requests.post(url, json=myobj, headers=header)
    
    if response.status_code == 400:
        return {
            'anger': None,
            'disgust': None,
            'fear': None,
            'joy': None,
            'sadness': None,
            'dominant_emotion': None
        }
        
    formatted_response = json.loads(response.text)
    emotions = formatted_response['emotionPredictions'][0]['emotion']
    
    anger_score = emotions['anger']
    disgust_score = emotions['disgust']
    fear_score = emotions['fear']
    joy_score = emotions['joy']
    sadness_score = emotions['sadness']
    
    dominant_emotion = max(emotions, key=emotions.get)
    
    return {
        'anger': anger_score,
        'disgust': disgust_score,
        'fear': fear_score,
        'joy': joy_score,
        'sadness': sadness_score,
        'dominant_emotion': dominant_emotion
    }
```

#### Activity 2: Updated `server.py` handling blank input (`None` dominant emotion) (1 Point)
```python
from flask import Flask, render_template, request
from EmotionDetection.emotion_detection import emotion_detector

app = Flask("Emotion Detector")

@app.route("/emotionDetector")
def sent_detector():
    text_to_analyze = request.args.get('textToAnalyze')
    response = emotion_detector(text_to_analyze)
    anger = response['anger']
    disgust = response['disgust']
    fear = response['fear']
    joy = response['joy']
    sadness = response['sadness']
    dominant_emotion = response['dominant_emotion']
    
    if dominant_emotion is None:
        return "Invalid text! Please try again!"
        
    return (
        f"For the given statement, the system response is 'anger': {anger}, "
        f"'disgust': {disgust}, 'fear': {fear}, 'joy': {joy} and 'sadness': {sadness}. "
        f"The dominant emotion is {dominant_emotion}."
    )

@app.route("/")
def render_index_page():
    return render_template('index.html')

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

#### Activity 3: Screenshot Upload (1 Point)
- **File Name:** `7c_error_handling_interface.png`
- **Action:** Capture the browser displaying `"Invalid text! Please try again!"` when submitting a blank input.

---

### Task 8: Run static code analysis (2 Points)

#### Activity 1: Clean `server.py` code passing PyLint (1 Point)
```python
"""Flask web server for the Emotion Detection application."""

from flask import Flask, render_template, request
from EmotionDetection.emotion_detection import emotion_detector

app = Flask("Emotion Detector")


@app.route("/emotionDetector")
def sent_detector():
    """Analyze the input text and return formatted emotion scores."""
    text_to_analyze = request.args.get('textToAnalyze')
    response = emotion_detector(text_to_analyze)
    anger = response['anger']
    disgust = response['disgust']
    fear = response['fear']
    joy = response['joy']
    sadness = response['sadness']
    dominant_emotion = response['dominant_emotion']

    if dominant_emotion is None:
        return "Invalid text! Please try again!"

    return (
        f"For the given statement, the system response is 'anger': {anger}, "
        f"'disgust': {disgust}, 'fear': {fear}, 'joy': {joy} and 'sadness': {sadness}. "
        f"The dominant emotion is {dominant_emotion}."
    )


@app.route("/")
def render_index_page():
    """Render the main index HTML page."""
    return render_template('index.html')


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

#### Activity 2: Terminal output showing 10.00/10 score (1 Point)
*Run in terminal:*
```bash
pylint server.py
```
*Paste your terminal output below:*
```text
--------------------------------------------------------------------
Your code has been rated at 10.00/10 (previous run: X.XX/10, +X.XX)
```