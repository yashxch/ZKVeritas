# ZKVeritas

A Privacy-Preserving Framework for Authenticity Verification of Synthetic Healthcare Data

## Overview

ZKVeritas is a framework designed to ensure the authenticity of synthetic healthcare datasets without exposing sensitive information. The system combines statistical validation, cryptographic hashing, and a Zero-Knowledge Proof (ZKP) inspired verification mechanism to enable secure and trustworthy data sharing.

The framework addresses a critical challenge in synthetic data usage: verifying whether generated data is genuinely derived from an authentic dataset while maintaining complete privacy.

## Problem Statement

Healthcare and AI applications require large datasets for research and model development. However, strict data privacy regulations restrict access to real patient data. Synthetic data offers a solution, but there is no reliable way to verify its authenticity.

ZKVeritas solves this by providing:

* Verification of synthetic data authenticity
* Preservation of privacy without exposing original datasets
* Assurance of statistical similarity and data integrity

## Key Features

* Synthetic Data Generation using Gaussian-based statistical modeling
* Statistical Validation to measure similarity between real and synthetic datasets
* Data Independence Check to ensure no real records are replicated
* Cryptographic Hashing (SHA-256) for dataset fingerprinting and integrity
* Zero-Knowledge Inspired Verification for authenticity validation
* User Interface for dataset upload, comparison, and result visualization

## System Architecture

The system consists of the following modules:

1. Dataset Upload and Preprocessing
2. Synthetic Data Generation Engine
3. Statistical Validation Module
4. Data Independence Check
5. Cryptographic Hashing Module
6. Zero-Knowledge Verification Engine
7. Visualization and User Interface

## Workflow

1. User uploads a real dataset
2. Dataset is preprocessed and cleaned
3. Synthetic dataset is generated using statistical modeling
4. Statistical similarity between datasets is evaluated
5. Data independence is verified
6. SHA-256 hash is generated for integrity verification
7. Zero-Knowledge challenge–response verifies authenticity without revealing original data
8. Results are displayed through the user interface

## Technologies Used

* Python
* NumPy, Pandas
* Cryptographic hashing (SHA-256)
* Frontend (HTML/CSS/JavaScript or React-based UI)

## Results

* High statistical similarity between real and synthetic datasets
* No duplication of real records in synthetic data
* Successful detection of mismatched or unrelated datasets
* Privacy preserved during verification process

## Limitations

* ZKP mechanism is a simplified implementation (not a full cryptographic protocol)
* Performance overhead due to hashing and verification
* Limited testing on large-scale datasets

## Future Work

* Integration of advanced Zero-Knowledge Proof frameworks
* Support for multiple synthetic data generation techniques
* Scalability improvements for large datasets
* Deployment in real-world healthcare environments

## How to Run

1. Clone the repository
2. Install required dependencies
3. Run the backend server
4. Launch the frontend interface
5. Upload dataset and initiate verification

## Contribution

Contributions are welcome. Please fork the repository and submit a pull request with improvements or enhancements.

## License

This project is intended for academic and research purposes.
