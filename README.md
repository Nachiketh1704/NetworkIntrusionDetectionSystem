# Network Intrusion Detection System

A machine learning-based network intrusion detection system that uses Random Forest Regressor to identify and classify network intrusions in real-time. This project leverages IBM Watson Studio's AutoAI capabilities to create an intelligent system that can detect various types of network attacks and anomalies.

## 🚀 Features

- **Automated Machine Learning**: Utilizes IBM Watson Studio AutoAI for optimal model selection and hyperparameter tuning
- **Incremental Learning**: Supports continuous model training with new data batches
- **Real-time Detection**: Capable of processing network traffic data in real-time
- **High Accuracy**: Uses ensemble methods including Random Forest, XGBoost, and LightGBM
- **Scalable Architecture**: Designed to handle large-scale network monitoring
- **Cloud Deployment**: Ready for deployment on IBM Cloud with Watson Studio

## 📊 Project Overview

This Network Intrusion Detection System (NIDS) is designed to:

- Monitor network traffic patterns
- Detect various types of intrusions and attacks
- Provide real-time alerts for suspicious activities
- Learn from new data to improve detection accuracy
- Scale to handle enterprise-level network monitoring

### Target Variable

The system predicts `dst_host_srv_serror_rate` - a key metric that indicates the percentage of connections to the same service as the current connection that have "SYN" errors.

## 🛠️ Technology Stack

- **Python 3.11**
- **IBM Watson Studio AutoAI**
- **Scikit-learn 1.3.x**
- **SnapML 1.14.x**
- **Lale 0.8.3**
- **AutoAI-libs 2.0**
- **Matplotlib** (for visualization)

## 🚀 Getting Started

### Prerequisites

- IBM Cloud account with Watson Studio access
- Python 3.11 or higher
- IBM Cloud API key

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Nachiketh1704/NetworkIntrusionDetectionSystem.git
   cd NetworkIntrusionDetectionSystem
   ```

2. **Install required packages**

   ```bash
   pip install ibm-watsonx-ai
   pip install autoai-libs~=2.0
   pip install scikit-learn==1.3.*
   pip install -U lale~=0.8.3
   pip install snapml==1.14.*
   ```

3. **Set up IBM Cloud credentials**
   - Obtain your IBM Cloud API key from the [IBM Cloud Console](https://cloud.ibm.com/iam/apikeys)
   - Configure your deployment URL and project ID in the notebook

### Configuration

The system requires the following configuration parameters:

- **API Key**: Your IBM Cloud API key
- **Project ID**: Your Watson Studio project ID
- **Deployment URL**: Your IBM Cloud deployment URL
- **Data Asset ID**: Reference to your training dataset

## 📖 Usage

### 1. Open the Jupyter Notebook

Launch the main notebook:

```bash
jupyter notebook "_P5 - Snap Random Forest Regressor_ Network Int....ipynb"
```

### 2. Configure Credentials

Update the following variables in the notebook:

- `api_key`: Your IBM Cloud API key
- `project_id`: Your Watson Studio project ID
- `deployment_url`: Your IBM Cloud deployment URL

### 3. Run the Pipeline

The notebook contains several key sections:

1. **Setup**: Install dependencies and configure connections
2. **Incremental Learning**: Train the model with batch data
3. **Model Testing**: Evaluate model performance
4. **Model Storage**: Save the trained model
5. **Deployment**: Deploy as a web service

### 4. Model Training

The system supports incremental learning with the following features:

- **Batch Processing**: Processes data in configurable batch sizes (default: 25,192 rows)
- **Learning Curves**: Visualizes training progress and performance
- **Cross-validation**: Uses holdout sets for model evaluation
- **Ensemble Methods**: Combines multiple algorithms for better accuracy

### 5. Deployment

The trained model can be deployed as a web service:

```python
# Create deployment
deploy_meta = {
    client.deployments.ConfigurationMetaNames.NAME: "Incrementally trained AutoAI pipeline",
    client.deployments.ConfigurationMetaNames.ONLINE: {},
}

deployment_details = client.deployments.create(artifact_uid=model_id, meta_props=deploy_meta)
```

## 🔧 Model Architecture

The system uses an ensemble of machine learning algorithms:

- **SnapRandomForestRegressor**: Primary algorithm for intrusion detection
- **XGBoost**: Gradient boosting for improved accuracy
- **LightGBM**: Light gradient boosting machine
- **ExtraTreesRegressor**: Extremely randomized trees
- **SnapBoostingMachineRegressor**: Snap boosting for large datasets

### Feature Engineering

The AutoAI pipeline automatically handles:

- Feature selection and engineering
- Data preprocessing
- Hyperparameter optimization
- Model ensemble creation

## 📈 Performance Metrics

The system uses the following evaluation metrics:

- **Root Mean Squared Error (RMSE)**: Primary optimization metric
- **Learning Curves**: Track training progress over time
- **Cross-validation**: Ensure model generalization

## 🔒 Security Considerations

- API keys and credentials should be kept secure
- Network data should be anonymized when possible
- Regular model updates help maintain detection accuracy
- Monitor for false positives and adjust thresholds as needed

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the IBM International License Agreement for Non-Warranted Programs. See the [License Terms](https://www14.software.ibm.com/cgi-bin/weblap/lap.pl?li_formnum=L-AMCU-BYC7LF) for more details.

## 🙏 Acknowledgments

- IBM Watson Studio for providing the AutoAI platform
- The open-source machine learning community
- Contributors to the scikit-learn and related libraries

## 📞 Support

For support and questions:

- Check the [IBM Watson Studio documentation](https://dataplatform.cloud.ibm.com/docs/content/wsj/analyze-data/autoai-notebook.html)
- Review the [AutoAI site](https://www.ibm.com/cloud/watson-studio/autoai) for tutorials and examples
- Contact IBM Cloud support for platform-related issues

## 🔄 Version History

- **v1.0**: Initial release with Random Forest-based intrusion detection
- Auto-generated notebook with incremental learning capabilities
- Support for batch processing and real-time deployment

---

**Note**: This is an auto-generated notebook from IBM Watson Studio AutoAI. Modifications may affect the pipeline's ability to run successfully. For optimal results, consider retraining the AutoAI experiment with new data if the dataset changes significantly.
