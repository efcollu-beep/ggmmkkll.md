graph TD
    subgraph "Bağımsız Değişkenler (Yordayıcılar)"
        A["<b>KİŞİLİK ÖZELLİKLERİ</b><br/>- Nevrotiklik<br/>- Dışa Dönüklük<br/>- Sorumluluk<br/>- Uyumluluk<br/>- Deneyime Açıklık"]
        B["<b>DEMOGRAFİK DEĞİŞKENLER</b><br/>- Cinsiyet<br/>- Yaş<br/>- Eğitim Düzeyi<br/>- Medeni Durum"]
    end

    subgraph "Bağımlı Değişken (Yordanan)"
        C["<b>SOSYAL MEDYA BAĞIMLILIĞI</b>"]
    end

    A -- Etkiyi İnceler --> C
    B -- Etkiyi İnceler --> C

    style A fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px
    style B fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px
    style C fill:#f8cecc,stroke:#b85450,stroke-width:2px
  
