# 프로젝트 개요

MLkit text recognition을 이용한 약 인식과 복용 약 관리 앱 개발

## 사용 기술
+ Kotlin
+ Google MLkit
+ recycler viewer
+ image cropper
+ kakao API
+ jsoup

## 회고록
- [[🧾 1주차 회고록|🧾 1주차 회고록]]
<!--
<details>
<summary>📝 1주차 주간 회고</summary>
<div markdown="1">

- [[🧾 WEEK 1 팀 회고록|🧾-WEEK-1-팀-회고록]]
- [[👨🏻‍💻 WEEK 1 개인 회고록 |👨🏻‍💻-WEEK-1-개인-회고록]]


</div>
</details>
-->

## 1주차 
### 👩‍💻 구현 사항
+ Google ML KIT를 사용해 이미지의 Text를 인식해 text를 화면에 나오도록 구현

**1. 의존성 추가**
```
dependencies{
    //...

    //mlkit
    //implementation 'com.google.android.gms:play-services-mlkit-text-recognition:18.0.1' <- Cannot recognize Korean
    // To recognize Korean script
    implementation("com.google.mlkit:text-recognition-korean:16.0.0-beta5")
}
```
**2. 공식 문서를 참고해 함수 구현**

🔗 [Reference for Google ML KIT](https://developers.google.com/ml-kit/vision/text-recognition/v2/android?hl=ko)

---
### 📃 issue 해결사항
**1. `import com.and.databinding.ActivityMainBinding` 에서 ```unresolved reference : databinding```발생**
> + **build.gradle 파일에 databinding 추가 필요**

     📁 app/build.gradle.kts
     ```
     //...
     android{
     //...
         buildFeatures {
             //noinspection DataBindingWithoutKapt
             dataBinding =true // 데이터 바인딩 활성화
         }
     } 
     ```

> + **activity_main.xml 파일 전체는 \<layout\>\</layout\>으로 감싸주어야 함**

     📁 app/src/main/res/layout/activity_main.xml
     ```
     <?xml version="1.0" encoding="utf-8"?>
     <layout xmlns:android="http://schemas.android.com/apk/res/android"
         xmlns:app="http://schemas.android.com/apk/res-auto"
         xmlns:tools="http://schemas.android.com/tools">
         <androidx.appcompat.widget.LinearLayoutCompat
     <!-- ... -->
         </androidx.appcompat.widget.LinearLayoutCompat>
     </layout>
     ```

**2. 실행한 애플리케이션에 등록할 이미지가 보이지 않는 문제 발생 ▶️ ADM 으로 실행한 디바이스에 이미지를 넣는 방법**<br>
> a. Run App을 한 후 <br>
> b. View -> Tool Windows -> Device File Explorer<br>
> c. Storage -> emulated -> 0 -> Pictures 에 원하는 이미지 upload<br>
> d. 실행한 Amulator의 Settings -> Storage -> SDCARD -> Pictures -> Menu -> Android SDK built for x86<br>
> e. 사진 선택 후 -> Move to ... -> Downloads > > a. Run App을 한 후 <br>

---
### 🪧 2주차 구현 계획
+ 카메라를 통한 text 인식 구현 
+ 사용할 알약 관련 api 찾아보기 