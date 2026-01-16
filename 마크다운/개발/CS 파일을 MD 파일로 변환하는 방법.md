---
title: CS 파일을 MD 파일로 변환하는 방법
date: 2024-10-23
tags:
  - sw
  - cs
  - md
  - 변환
  - 소스
  - 코드
  - 문서화
  - py
---
C# 소스 코드 파일(`.cs`)을 자동으로 마크다운 파일(`.md`)로 변환하려면 다양한 방법과 도구를 사용할 수 있습니다. 아래에서는 C# 파일을 마크다운으로 변환하는 구체적인 방법들을 소개합니다.

### 1. **Pygments를 사용한 C# 코드 하이라이팅**
`Pygments`는 다양한 프로그래밍 언어의 구문 하이라이팅을 지원하는 파이썬 라이브러리로, C# 코드도 마크다운으로 변환할 수 있습니다.

**설치**:
```bash
pip install Pygments
```

**사용 방법**:
```bash
pygmentize -f html -l csharp -O style=monokai -o output.md input.cs
```

이 명령은 `input.cs` 파일을 읽어 `output.md` 파일에 C# 코드를 하이라이팅하여 마크다운 형식으로 저장합니다.

### 2. **Pandoc을 사용한 변환**
`Pandoc`은 파일 형식 간 변환을 지원하는 강력한 도구입니다. `.cs` 파일을 바로 마크다운 파일로 변환할 수 있습니다.

**설치**:
```bash
sudo apt install pandoc
```

**사용 방법**:
```bash
pandoc input.cs -o output.md
```

이 명령은 `input.cs` 파일을 읽고, 해당 내용을 마크다운 파일(`output.md`)로 변환합니다. 코드 블록은 자동으로 마크다운 형식에 맞춰 변환됩니다.

### 3. **수동 변환**
간단한 C# 코드 파일을 수동으로 마크다운 형식으로 변환하는 방법도 있습니다. 마크다운에서 코드 블록을 작성할 때는 세 개의 백틱(```` ``)과 언어 이름을 사용하여 코드의 형식을 유지할 수 있습니다.

**예시**:
1. `.cs` 파일의 코드:
    ```csharp
    // C# Example
    using System;

    namespace HelloWorld
    {
        class Program
        {
            static void Main(string[] args)
            {
                Console.WriteLine("Hello, World!");
            }
        }
    }
    ```

2. 해당 코드를 마크다운으로 변환:
    ```markdown
    ```csharp
    // C# Example
    using System;

    namespace HelloWorld
    {
        class Program
        {
            static void Main(string[] args)
            {
                Console.WriteLine("Hello, World!");
            }
        }
    }
    ```
    ```

### 4. **Visual Studio Code 확장 프로그램을 사용한 자동 변환**
`Visual Studio Code`에는 C# 파일을 마크다운 파일로 변환할 수 있는 여러 확장 기능이 있습니다. 아래와 같은 확장 프로그램을 활용하면 소스 코드를 쉽게 마크다운 형식으로 변환할 수 있습니다.

- **Paste and Indent**: 복사한 코드를 바로 마크다운 파일에 붙여넣는 동안 자동으로 마크다운 형식의 코드 블록을 추가합니다.
- **Markdown All in One**: 마크다운 문서 작성과 편집을 도와주는 확장 프로그램으로, 코드 블록도 지원합니다.

### 5. **notebook을 사용한 변환**
Jupyter Notebook에서 C# 커널을 사용하면 `.ipynb` 파일에서 C# 코드를 실행할 수 있으며, 이를 바로 마크다운 파일로 내보낼 수 있습니다.

**설치 및 사용**:
```bash
jupyter nbconvert --to markdown notebook.ipynb
```

이 명령어는 `.ipynb` 파일을 읽어 마크다운 파일로 변환해줍니다. 코드 블록도 마크다운 형식으로 변환됩니다.

### 6. **온라인 변환기 사용**
간단하게 C# 코드를 마크다운 파일로 변환하고 싶다면, 온라인 구문 하이라이터나 변환기를 사용할 수 있습니다. 일부 온라인 도구는 C# 소스 코드 파일을 업로드하고, 이를 마크다운 형식으로 변환할 수 있습니다.

- **[Dillinger](https://dillinger.io/)**: 마크다운 파일을 편집 및 생성하는 온라인 도구로, 코드를 복사해 붙여넣으면 코드 블록을 마크다운으로 변환할 수 있습니다.
- **[tohtml.com](https://tohtml.com/)**: 코드 하이라이팅을 지원하는 온라인 도구로, C# 코드를 하이라이트하고 마크다운으로 내보낼 수 있습니다.

---

위의 방법들 중 하나를 선택하면 `.cs` 파일을 마크다운 파일로 쉽게 변환할 수 있습니다. Pandoc과 같은 도구는 파일 변환을 빠르게 처리할 수 있으며, Visual Studio Code 확장 프로그램도 매우 유용합니다.

[[DefaultTemplate]]