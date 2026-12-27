# Samsung Firmware Monitor

Unofficial Galaxy firmware and security update monitor for Windows. **v0.3.17**

[한국어](#한국어) · [English](#english) · [日本語](#日本語) · [Русский](#русский)

## 한국어

Samsung Firmware Monitor는 Galaxy 기기의 모델 번호와 판매 지역을 검색하고, 선택한 CSC(국가·통신사 코드)의 펌웨어 및 보안 업데이트 정보를 확인하는 Windows 프로그램입니다. 삼성전자 공식 앱이 아니며 펌웨어를 설치하거나 기기를 변경하지 않습니다.

![Samsung Firmware Monitor 한국어 화면](Samsung%20Firmware%20Monitor%20.png)

### 주요 기능

- 제품명이나 모델 번호로 검색하고 한국, 일본, 러시아 등 판매 지역별 모델을 고릅니다.
- CSC를 선택하거나 직접 입력해 AP/PDA, CSC, CP 빌드와 Android 버전, 출시일, 보안 패치 날짜를 조회합니다.
- 제공되는 경우 공식 업데이트 기록과 보안 공지, CVE/SVE 링크를 확인합니다.
- 모델과 CSC를 감시 목록에 등록해 새 펌웨어를 추적합니다. 언어 자동 선택과 테마 설정을 지원합니다.

### 사용 방법

1. [Releases](https://github.com/M26Pershing90mm/Samsung-Firmware-Monitor/releases/tag/v0.3.17)에서 Windows EXE를 다운로드하고 아래 SHA-256과 비교합니다.
2. EXE를 실행하고 검색창에 제품명(예: S24) 또는 모델 번호를 입력합니다.
3. 실제 기기의 판매 지역과 모델 번호를 확인한 뒤 검색 결과에서 정확한 모델을 선택합니다.
4. CSC를 고르거나 직접 입력한 다음 **펌웨어 조회**를 누릅니다. 결과에서 빌드, 보안 패치 날짜, 공식 변경 내역을 확인합니다.
5. 새 버전을 추적하려면 **감시 등록**을 누릅니다. 정확한 모델 번호와 CSC는 기기의 설정에서 확인하세요.

**파일 검증:** Samsung.Firmware.Monitor.0.3.17.exe · 9,093,120 bytes · SHA-256: `f884b6cd4c3262ada2d10f17dbb123bbb4c3a419cde8b958fde841fd2de3ca03`

[해당 SHA-256의 VirusTotal 검사 결과](https://www.virustotal.com/gui/file/f884b6cd4c3262ada2d10f17dbb123bbb4c3a419cde8b958fde841fd2de3ca03/detection)를 확인할 수 있습니다. 탐지 결과만으로 안전성이나 악성 여부가 확정되지는 않습니다. 패치 날짜만으로 특정 취약점의 수정 여부를 판단하지 말고 공식 공지를 함께 확인하세요.

소스 코드는 공개되지 않습니다. GitHub의 자동 생성 Source code ZIP은 EXE의 원본 소스가 아닙니다. 이 저장소에 오픈소스 라이선스는 부여되지 않았습니다. [Ko-fi 후원](https://ko-fi.com/sakai38666) · [쉿 후원](https://shhh.to/c/sakai)

[↑ 언어 선택](#samsung-firmware-monitor)

## English

Samsung Firmware Monitor is a Windows app for looking up Galaxy firmware and security update information by device model, sales region and CSC (country/carrier code). It is an independent project, not an official Samsung app. It does not flash firmware or modify your device.

![Samsung Firmware Monitor English interface](screenshot-en.png)

### Features

- Search by device name or model number and choose the correct sales-region model.
- Query AP/PDA, CSC and CP builds, Android version, release date and security patch date for a selected CSC.
- Read official update history, security notices and CVE/SVE links when available.
- Add a model and CSC to the watch list to monitor new firmware. Automatic language selection and themes are available.

### How to use

1. Download the Windows EXE from [Releases](https://github.com/M26Pershing90mm/Samsung-Firmware-Monitor/releases/tag/v0.3.17) and verify its SHA-256 against the value below.
2. Run the EXE and search for a device name such as S24 or its model number.
3. Check your device's exact model number and sales region, then select the matching result.
4. Choose a CSC or enter it manually and click **Firmware lookup**. Review the builds, patch date and official update history.
5. Add that model and CSC to the **Watchlist** to track future releases. Check the device settings for your actual model and CSC.

**File verification:** Samsung.Firmware.Monitor.0.3.17.exe · 9,093,120 bytes · SHA-256: `f884b6cd4c3262ada2d10f17dbb123bbb4c3a419cde8b958fde841fd2de3ca03`

See the [VirusTotal report for this SHA-256](https://www.virustotal.com/gui/file/f884b6cd4c3262ada2d10f17dbb123bbb4c3a419cde8b958fde841fd2de3ca03/detection). Detection counts alone do not establish whether a file is safe or malicious. A patch date alone does not prove that a particular vulnerability is fixed; consult the applicable official notice.

The application's source code is not published. GitHub's automatic Source code ZIP does not contain it. No open-source license is granted for this repository. [Support on Ko-fi](https://ko-fi.com/sakai38666) · [Support on Shhh](https://shhh.to/c/sakai)

[↑ Languages](#samsung-firmware-monitor)

## 日本語

Samsung Firmware Monitor は、Galaxy 端末のモデル番号、販売地域、CSC（国・通信事業者コード）からファームウェアとセキュリティ更新情報を確認する Windows アプリです。Samsung の公式アプリではありません。ファームウェアの書き込みや端末の変更は行いません。

![Samsung Firmware Monitor 日本語画面](screenshot-ja.png)

### 主な機能

- 製品名またはモデル番号で検索し、販売地域に合ったモデルを選択できます。
- CSC を選択または入力して、AP/PDA・CSC・CP のビルド、Android バージョン、公開日、セキュリティパッチの日付を確認できます。
- 提供されている場合は、公式更新履歴、セキュリティ情報、CVE/SVE リンクを参照できます。
- モデルと CSC を監視リストに登録できます。言語の自動選択とテーマ設定にも対応しています。

### 使い方

1. [Releases](https://github.com/M26Pershing90mm/Samsung-Firmware-Monitor/releases/tag/v0.3.17) から Windows 用 EXE をダウンロードし、下記の SHA-256 と照合します。
2. EXE を起動し、製品名（例：S24）またはモデル番号で検索します。
3. 端末の設定でモデル番号と販売地域を確認し、一致するモデルを選びます。
4. CSC を選択するか直接入力して **ファームウェア照会** を押します。ビルド、パッチ日付、公式更新履歴を確認します。
5. 新しい更新を追跡する場合は監視リストに登録します。

**ファイルの確認:** Samsung.Firmware.Monitor.0.3.17.exe · 9,093,120 bytes· SHA-256: `f884b6cd4c3262ada2d10f17dbb123bbb4c3a419cde8b958fde841fd2de3ca03`

[VirusTotal の検査結果](https://www.virustotal.com/gui/file/f884b6cd4c3262ada2d10f17dbb123bbb4c3a419cde8b958fde841fd2de3ca03/detection)も参照できます。検出数だけで安全性や悪性を断定しないでください。パッチ日付だけで特定の脆弱性が修正されたとは判断できません。公式の告知も確認してください。

アプリのソースコードは公開していません。GitHub が自動生成する Source code ZIP にアプリのソースコードは含まれません。このリポジトリにオープンソースライセンスは付与されていません。[Ko-fi で支援](https://ko-fi.com/sakai38666) · [Shhhで支援](https://shhh.to/c/sakai)

[↑ 言語選択](#samsung-firmware-monitor)

## Русский

Samsung Firmware Monitor — приложение для Windows, которое показывает сведения о прошивках и обновлениях безопасности устройств Galaxy по модели, региону продаж и CSC (коду страны или оператора). Это независимый проект, неофициальное приложение Samsung. Оно не устанавливает прошивки и не изменяет устройство.

![Интерфейс Samsung Firmware Monitor на русском языке](screenshot-ru.png)

### Возможности

- Поиск по названию устройства или номеру модели с выбором варианта для нужного региона продаж.
- Просмотр сборок AP/PDA, CSC и CP, версии Android, даты выпуска и даты исправлений безопасности для выбранного CSC.
- Просмотр официальной истории обновлений, бюллетеней безопасности и ссылок на CVE/SVE, если они доступны.
- Добавление модели и CSC в список наблюдения. Доступны автоматический выбор языка и темы оформления.

### Как пользоваться

1. Скачайте EXE для Windows в разделе [Releases](https://github.com/M26Pershing90mm/Samsung-Firmware-Monitor/releases/tag/v0.3.17) и сравните SHA-256 с указанным ниже.
2. Запустите EXE и найдите устройство по названию (например, S24) или номеру модели.
3. Сверьте номер модели и регион продаж в настройках устройства, затем выберите подходящий вариант в результатах.
4. Выберите CSC или введите его вручную и нажмите **Поиск прошивки**. Изучите сборки, дату патча и официальную историю изменений.
5. Для отслеживания новых версий добавьте модель и CSC в список наблюдения.

**Проверка файла:** Samsung.Firmware.Monitor.0.3.17.exe · 9 093 120 байт · SHA-256: `f884b6cd4c3262ada2d10f17dbb123bbb4c3a419cde8b958fde841fd2de3ca03`

Доступен [отчёт VirusTotal для этого SHA-256](https://www.virustotal.com/gui/file/f884b6cd4c3262ada2d10f17dbb123bbb4c3a419cde8b958fde841fd2de3ca03/detection). Одного числа срабатываний недостаточно для вывода о безопасности файла. Дата патча сама по себе не подтверждает исправление конкретной уязвимости: сверяйтесь с официальным бюллетенем.

Исходный код приложения не опубликован. Автоматически созданный GitHub архив Source code ZIP его не содержит. Открытая лицензия для этого репозитория не предоставляется. [Поддержать через Ko-fi](https://ko-fi.com/sakai38666) · [Поддержать через Shhh](https://shhh.to/c/sakai)

[↑ Выбор языка](#samsung-firmware-monitor)
