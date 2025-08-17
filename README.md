# Gemini 멀티모달 분석기

다양한 Gemini 모델을 활용하여 이미지 및 비디오를 분석하는 파이썬 클래스입니다.

## ✨ 기능

  - **이미지 분석**: 로컬 이미지 파일을 기반으로 텍스트 설명을 생성합니다.
  - **비디오 분석**: 로컬 비디오 파일을 분석하고 내용을 요약하거나 설명합니다.
  - **모델 변경**: 필요에 따라 다른 Gemini 모델로 쉽게 전환할 수 있습니다. (`gemini-1.5-flash`, `gemini-1.0-pro` 등)
  - **커스텀 프롬프트**: 기본 프롬프트 외에 사용자가 원하는 프롬프트를 직접 지정하여 분석을 요청할 수 있습니다.

## ⚙️ 설치 및 환경 설정

이 프로젝트는 **Conda**를 사용하여 가상 환경을 관리합니다.

### 1\. Conda 가상 환경 생성 및 활성화

Python **3.10** 버전으로 `gemini_analyzer`라는 이름의 Conda 가상 환경을 생성합니다.

```bash
# Conda 가상 환경 생성
conda create -n gemini_analyzer python=3.10

# 생성된 가상 환경 활성화
conda activate gemini_analyzer
```

### 2\. 라이브러리 설치

활성화된 가상 환경에서 필요한 라이브러리를 설치합니다.

```bash
# Google Cloud AI Platform 라이브러리 설치
pip install google-cloud-aiplatform
```

### 3\. Google Cloud 인증 설정

Gemini API를 사용하려면 Google Cloud 인증이 필요합니다. 코드 내의 `ENV_AUTH`는 **서비스 계정 키(JSON 파일)의 경로를 담는 환경 변수**를 의미합니다.

  - **`ENV_AUTH` 변수란?**: Google Cloud 프로젝트에 접근할 권한이 담긴 `json` 파일의 전체 경로를 지정하는 변수입니다.
  - **예시 경로**:
    ```
    "/home/pia/jsi/ICCE_2025/assets/gmail-361002-cbcf95afec4a.json"
    ```
  - **서비스 계정 키 발급**: 서비스 계정 키(`json` 파일)를 발급받는 방법은 아래 Notion 링크를 참고하세요.
    > 🔑 **[인증 파일 발급 가이드 (Notion 링크)](https://www.notion.so/piaspace/Google-Cloud-Sharing-1996a557fb8e8019be87e2c50e4c4cf7?source=copy_link#1d56a557fb8e804bb856ef6fede65786)**

코드에서 이 경로를 올바르게 설정해야 정상적으로 작동합니다.

## 🚀 사용법

### 1\. 클래스 가져오기 및 초기화

```python
from gemini.gemini_api import GeminiImageAnalyzer

# 클래스 초기화 (기본 모델: gemini-1.5-flash)
# project와 location은 본인의 Google Cloud 환경에 맞게 수정하세요.
analyzer = GeminiImageAnalyzer(project="your-gcp-project-id", location="us-central1")
```

### 2\. 이미지 분석

`analyze_image()` 메서드를 사용하여 이미지를 분석할 수 있습니다.

```python
custom_prompt = "이 이미지에 있는 모든 텍스트를 추출하고, 주요 객체가 무엇인지 알려줘."
result = analyzer.analyze_image("path/to/your/image.jpg", custom_prompt=custom_prompt)
print(result)
```

### 3\. 비디오 분석

`analyze_video()` 메서드를 사용하여 비디오를 분석할 수 있습니다.

```python
video_path = "path/to/your/video.mp4"
result = analyzer.analyze_video(video_path)
print(result)
```

### 4\. 모델 변경

`change_model()` 메서드를 사용하여 언제든지 다른 모델로 전환할 수 있습니다.

```python
# gemini-1.0-pro 모델로 변경
analyzer.change_model("gemini-1.0-pro-vision")

# 변경된 모델로 이미지 분석
result = analyzer.analyze_image("path/to/another/image.png")
print(f"[{analyzer.model_name}] 분석 결과: {result}")
```

## ⚖️ 결과값 파싱 및 구조화 (JSON 출력 강제)

모델이 생성하는 결과가 "이상 상황 구간은 15초부터 25초까지입니다." 와 같은 자연어 텍스트일 경우, 프로그램이 후속 처리를 위해 이 정보를 파싱하기가 매우 까다롭습니다. 모델의 응답 스타일이 조금만 바뀌어도 파싱 로직이 깨질 수 있어 안정성이 떨어집니다.

**안정적인 애플리케이션을 개발하려면, 프롬프트를 통해 모델이 특정 구조(예: JSON)로 응답하도록 강제해야 합니다.**

### JSON 출력을 위한 프롬프트 예시

아래와 같이 프롬프트에 원하는 JSON 구조를 명확하게 명시하고, 예시를 제공하는 것이 좋습니다.

```python
json_prompt = """
이 비디오를 분석해서 비정상적이거나 특별한 이벤트가 발생하는 모든 구간을 찾아줘.
결과는 반드시 아래와 같은 JSON 형식의 리스트로만 응답해야 해. 다른 설명은 붙이지 마.
각 구간은 시작 시간(start)과 종료 시간(end)을 '분:초' 형식으로 포함하고, 해당 구간에 대한 간단한 설명(description)도 추가해줘.
만약 이상 상황이 없다면 빈 리스트 `[]`를 반환해줘.

[
  {
    "start": "00:15",
    "end": "00:25",
    "description": "한 사람이 갑자기 넘어짐."
  },
  {
    "start": "01:10",
    "end": "01:18",
    "description": "두 사람이 큰 소리로 다툼."
  }
]
"""
```

### 파싱 코드 예시

이렇게 구조화된 응답은 `json` 라이브러리를 통해 손쉽게 파싱하여 활용할 수 있습니다.

````python
import json

video_path = "path/to/cctv_video.mp4"
result_str = analyzer.analyze_video(video_path, custom_prompt=json_prompt)

print("--- 모델 원본 응답 ---")
print(result_str)

try:
    # 모델이 응답 앞뒤로 ```json ... ``` 같은 마크다운을 붙이는 경우가 있어 제거
    if "```json" in result_str:
        clean_str = result_str.split("```json")[1].split("```")[0].strip()
    else:
        clean_str = result_str

    # JSON 문자열을 파이썬 객체(리스트)로 파싱
    abnormal_sections = json.loads(clean_str)

    print("\n--- 파싱 결과 ---")
    if not abnormal_sections:
        print("이상 상황이 감지되지 않았습니다.")
    else:
        for section in abnormal_sections:
            print(f"이상 상황 발생: {section['start']} ~ {section['end']}")
            print(f"내용: {section['description']}\n")

except (json.JSONDecodeError, IndexError) as e:
    print(f"\n❌ JSON 파싱 오류: {e}")
    print("모델이 유효한 JSON 형식을 반환하지 않았습니다.")
````

## ⚠️ 오류 처리

API 호출 중 오류가 발생하면, 예외 처리 로직에 따라 오류 메시지가 반환됩니다.

**반환 형식**: `❌ gemini 오류 발생 ({모델명}): {오류 내용}`

**예시**:

```
❌ gemini 오류 발생 (gemini-1.5-flash): 400 The file format is not supported.
```