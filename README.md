# 🎙️ Emotion Recognition from Speech

[![CodeAlpha](https://img.shields.io/badge/CodeAlpha-Internship-blue)](https://www.codealpha.tech/)
[![Python](https://img.shields.io/badge/Python-3.8+-green.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.19.0-orange.svg)](https://www.tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📌 Project Overview

This project is part of the **CodeAlpha Machine Learning Internship - Task 2**. It implements an advanced **Emotion Recognition system** that identifies human emotions from speech audio using deep learning techniques with **CNN + LSTM** architecture and **MFCC (Mel-Frequency Cepstral Coefficients)** feature extraction.

The system recognizes **6 distinct emotions**:
- 😐 Neutral
- 😌 Calm
- 😊 Happy
- 😢 Sad
- 😠 Angry
- 😨 Fearful

---

## 🔗 Quick Links

- **Colab Notebook**: [Open in Google Colab](https://colab.research.google.com/drive/12xTWdYbU8iPViF_fd6TysNTMskefx-NP)
- **Repository**: [GitHub Repository](https://github.com/bipinjr/CodeAlpha_Emotion_Recognition_from_Speech)
- **CodeAlpha**: [Visit Website](https://www.codealpha.tech/)

---

## 🛠️ Technical Stack

### **Libraries & Frameworks**
```python
- TensorFlow 2.19.0
- Keras 3.10.0
- NumPy 2.0.2
- librosa (audio processing)
- matplotlib & seaborn (visualizations)
- scikit-learn (metrics & evaluation)
```

### **Model Architecture**

**Hybrid CNN-LSTM Network:**

1. **Convolutional Layers**
   - Conv1D(64 filters, kernel=5) + ReLU
   - Batch Normalization
   - MaxPooling1D(pool_size=2)
   - Dropout(0.2)
   
   - Conv1D(128 filters, kernel=5) + ReLU
   - Batch Normalization
   - MaxPooling1D(pool_size=2)
   - Dropout(0.2)

2. **Recurrent Layers**
   - Bidirectional LSTM(128 units, return_sequences=True)
   - Dropout(0.3)
   
   - Bidirectional LSTM(64 units)
   - Dropout(0.3)

3. **Dense Layers**
   - Dense(64, activation='relu')
   - Dropout(0.4)
   - Dense(6, activation='softmax')

**Total Parameters**: ~500K trainable parameters

---

## 📊 Dataset

**Simulated MFCC Features** (for demonstration):
- **Samples**: 500 audio samples
- **Time Steps**: 130 per sample
- **MFCC Coefficients**: 40 per time step
- **Shape**: (500, 130, 40)
- **Classes**: 6 emotions (balanced distribution)

**Note**: In production, this would use real datasets like:
- RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)
- TESS (Toronto Emotional Speech Set)
- EMO-DB (Berlin Database of Emotional Speech)

---

## 🚀 Features

✅ **Speech Signal Processing** with librosa  
✅ **MFCC Feature Extraction** (40 coefficients)  
✅ **Deep Learning** with TensorFlow/Keras  
✅ **Bidirectional LSTM** for temporal dependencies  
✅ **CNN layers** for spatial feature learning  
✅ **Comprehensive Visualizations**:
   - Emotion distribution charts
   - MFCC feature heatmaps
   - Training/validation accuracy & loss curves
   - Confusion matrix
   - Per-class accuracy breakdown

---

## 📈 Training Configuration

```python
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Epochs: 20 (with Early Stopping)
- Batch Size: 32
- Validation Split: 20%
- Callbacks:
  • EarlyStopping (patience=5)
  • ReduceLROnPlateau (factor=0.5, patience=3)
```

---

## 📉 Model Performance

### **Metrics**
- **Test Accuracy**: To be calculated after training
- **Precision, Recall, F1-Score**: Per-class metrics available
- **Confusion Matrix**: Visual representation of predictions
- **Per-Class Accuracy**: Individual emotion recognition rates

---

## 💻 How to Run

### **Option 1: Google Colab (Recommended)**

1. Open the Colab notebook: [Click Here](https://colab.research.google.com/drive/12xTWdYbU8iPViF_fd6TysNTMskefx-NP)
2. Click on "Runtime" > "Run all"
3. Wait for all cells to execute
4. View results and visualizations

### **Option 2: Local Environment**

```bash
# Clone the repository
git clone https://github.com/bipinjr/CodeAlpha_Emotion_Recognition_from_Speech.git
cd CodeAlpha_Emotion_Recognition_from_Speech

# Install dependencies
pip install tensorflow numpy matplotlib seaborn librosa scikit-learn

# Run the notebook
jupyter notebook Emotion_Recognition_from_Speech_CodeAlpha.ipynb
```

---

## 📁 Project Structure

```
CodeAlpha_Emotion_Recognition_from_Speech/
├── Emotion_Recognition_from_Speech_CodeAlpha.ipynb
├── README.md
└── requirements.txt (to be added)
```

---

## 🎯 Use Cases

- 📞 **Call Center Quality Analysis**: Monitor customer service emotions
- 🏥 **Mental Health Monitoring**: Detect emotional states in therapy
- 🤖 **Human-Computer Interaction**: Enhance AI assistant responses
- 🎮 **Gaming**: Adapt game difficulty based on player emotions
- 📱 **Mobile Applications**: Voice-based emotion detection apps
- 🚗 **Automotive**: Driver emotion monitoring for safety

---

## 📝 Implementation Highlights

### **1. Data Preprocessing**
- Normalization of MFCC features (mean=0, std=1)
- One-hot encoding for emotion labels
- Train-test split (80-20) with stratification

### **2. Model Training**
- Sequential model with functional API
- Mixed precision training support
- Real-time validation monitoring
- Model checkpointing for best weights

### **3. Evaluation & Analysis**
- Classification report (precision, recall, F1)
- Confusion matrix heatmap
- ROC curves for each class
- Per-class accuracy metrics

---

## 🔮 Future Enhancements

- [ ] Integrate real RAVDESS/TESS dataset
- [ ] Add attention mechanisms to LSTM
- [ ] Implement transfer learning with pre-trained models
- [ ] Add real-time emotion detection from microphone
- [ ] Deploy as REST API using FastAPI
- [ ] Create web interface for live predictions
- [ ] Add multi-language support
- [ ] Optimize model for edge devices

---

## 📚 References

1. **MFCC Feature Extraction**: [Librosa Documentation](https://librosa.org/)
2. **LSTM Networks**: [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)
3. **Speech Emotion Recognition**: [Research Papers](https://scholar.google.com/)
4. **TensorFlow**: [Official Documentation](https://www.tensorflow.org/)

---

## 👨‍💻 Author

**Bipin**  
- GitHub: [@bipinjr](https://github.com/bipinjr)
- LinkedIn: [Connect on LinkedIn](https://www.linkedin.com/in/bipinjr)
- Internship: CodeAlpha Machine Learning Program

---

## 🏆 Acknowledgments

- **CodeAlpha** for providing this learning opportunity
- TensorFlow and Keras teams for amazing frameworks
- Open-source community for datasets and resources

---

## 📄 License

This project is part of the CodeAlpha internship program.

---

## 📞 Contact

For any queries regarding this project:
- **Email**: [Your Email]
- **CodeAlpha**: services@codealpha.tech
- **Website**: https://www.codealpha.tech/

---

### ⭐ If you find this project helpful, please give it a star!

---

**Built with ❤️ for CodeAlpha Machine Learning Internship**
