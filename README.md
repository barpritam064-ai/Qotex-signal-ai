# Quotex Signal AI — Android chart-analysis prototype

## Included in this version
- User-approved Android MediaProjection screen capture with a foreground notification.
- Approximate candle extraction from visible green/red candle pixels in the supplied Quotex mobile layout.
- Approximate candle OHLC geometry from pixel positions (not exact exchange/broker prices).
- RSI(14), EMA(9/21/50 when enough candles are visible), MACD line/signal approximation, recent candle momentum, and simple support/resistance proximity filters.
- Conservative CALL CANDIDATE / PUT CANDIDATE / WAIT output. Low-quality or insufficient chart detections return WAIT.
- Experimental early preview during the 5–10 seconds before the next local minute boundary, followed by a recheck during the first 0–2 seconds of the new minute. This uses the phone clock as an approximation; it does not know Quotex server candle boundaries and must be calibrated against the displayed chart.
- Local candidate-signal history and manual WIN/LOSS marking. The displayed win rate is only based on manually marked outcomes.

## Important limits — read before trading
- This is experimental computer vision for the specific screen layout in the supplied screenshot. Different zoom, theme, screen size, chart position, overlays, or indicator settings can cause incorrect candle extraction.
- OHLC values are estimated from chart pixels and normalized vertical positions, not read from Quotex's underlying data feed. RSI/EMA/MACD and support/resistance therefore inherit visual-reading errors.
- Early timing is based on the Android device clock, not a verified Quotex server clock. If the chart candle boundary is offset, the preview/recheck can be mistimed. It cannot verify the broker's actual candle close, payout, OTC pricing process, or whether the chart is really set to 1 minute. The user must select the intended chart/timeframe.
- A score called a confidence/rule score is not a probability and is not evidence of accuracy. No win-rate claim is made. Test in demo mode and record a meaningful sample before considering any real-money use.
- Repeated screen scans are not independent confirmations. Candidate signals are prompts for manual review, not instructions to trade.
- The app does not place trades, click Quotex controls, bypass security, or guarantee profit.
- Screen capture may expose private information. Close unrelated apps and stop capture when finished.

## Build
1. Install Android Studio and Android SDK 35.
2. Open this folder as an existing Android Studio project.
3. Allow Gradle sync and resolve dependencies.
4. Use Build > Build APK(s).
5. Install the debug APK and grant screen-capture permission when prompted.

No Gradle wrapper is included. This source project has not been compiled or tested on a device in this environment.

## Cloud APK build (GitHub Actions)
This repository includes `.github/workflows/android-apk.yml`.
1. Create a GitHub repository and upload the contents of this project (the folder contents, not the enclosing folder).
2. Open the repository's **Actions** tab and select **Build Android APK**.
3. Select **Run workflow** (or push to `main`/`master`).
4. When the run succeeds, open that run and download the `QuotexSignalAI-debug-apk` artifact.
5. Extract the artifact ZIP to get `app-debug.apk`, then install it on your Android phone. Android may ask you to allow installation from that source.

This workflow is provided but has not been run here. A successful workflow run is required before an APK exists. The app remains an experimental chart-image analyzer; test only in demo mode first.
