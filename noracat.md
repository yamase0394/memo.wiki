# Oculus Lipsync v1.16.0
- フォーカスが外れてもリップシンクする
     - Unityをバックグラウンドで動かす
          - File>Build Setting>Player Setting>Run In Background
     - OVRLipSyncMicInput
          - `Update()`の以下の箇所をコメントアウト
               ```
               if (!focused)
                 StopMicrophone();
              ```
          - `OnApplicationFocus()`と`OnApplicationPause()`の中身をコメントアウト
- Animatorと組み合わせるとリップシンクしない
     - `OVRLipSyncContextMorphTarget()`の`Update()`を`LateUpdate()`に変更
