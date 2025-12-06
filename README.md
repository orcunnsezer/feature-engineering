# Diabetes Feature Engineering & Modelling

Bu proje Pima Indians Diabetes veri seti üzerinde **özellik mühendisliği**, ön işleme ve makine öğrenmesi modelleri uygulamaktadır.

## Yapılanlar
1. **Keşifsel Veri Analizi (EDA)**:
   - Veri yapısı, özet istatistikler, dağılımlar ve korelasyon analizi yapıldı.
2. **Eksik Değer ve Aykırı Değer İşlemleri**:
   - Glucose, Insulin, BMI, SkinThickness, BloodPressure sütunlarındaki 0 değerleri NaN olarak işaretlendi ve Outcome bazında ortalama ile dolduruldu.
   - Aykırı gözlemler IQR yöntemi ile tespit edilip eşik değerlerle sınırlandırıldı.
3. **Feature Engineering**:
   - Yaş, glikoz ve BMI için kategorik yeni değişkenler (AGE_NEW, GLUCOSE_NEW, BMI_NEW) üretildi.
   - Etkileşim feature'ları oluşturuldu (ör. GLUCOSE_INSULIN, INSULIN_BMI).
4. **Encoding ve Ölçekleme**:
   - Kategorik değişkenlere label / one-hot encoding uygulandı.
   - Numerik değişkenler RobustScaler ile ölçeklendi.
5. **Modelleme**:
   - RandomForest, LGBM, DecisionTree, LogisticRegression, XGBoost, KNN modelleri eğitildi ve test setinde performansları karşılaştırıldı.
   - Feature importance grafikleri üretildi.

## Nasıl çalıştırılır
1. Ortam: Python 3.x
2. Gerekenler: `requirements.txt` (pandas, numpy, scikit-learn, lightgbm, xgboost, seaborn, matplotlib)
3. Çalıştırma:
   ```bash
   python diabetes_feature_engineering.py
