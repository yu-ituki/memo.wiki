左手デバイスであれこれやってるとき、  
矢印キーやらなんやらを求められることがとても多くて嫌になった。  
のでAutoHotKeyでアレする。  

AutoHotKeyのインストール後、↓のスクリプトを適当な名前（拡張子はahk）にして保存して、  
あとはダブルクリックするだけで実行される。  

せっかくなので要らないCapsLockキーにwinキーを割り当てる形で実現した。  
* Alt + AWSD でアローキー
* CapsLockでwinキー

単純にやろうとしたらWin + shift + S とか、ただのShift + AWSD とか、色んな物が干渉し始めたので  
あれこれ潰していったらえらい長いスクリプトになった。  
現状がこれ。  


```
#Requires AutoHotkey v2.0

;DllCall("AllocConsole")

;------------------------------------.

global isAltAndCapslock := false
global isShiftAndCapslock := false

;------------------------------------.

Log(message) {
    logMessage := A_Now " - " message "`n"
    FileAppend(logMessage, "*")
}

HandleKeyPress(orgkey, modifiers, direction, flag, isSendOrgKey) {
    if (flag) {
        Send("#" modifiers orgkey ) 
    } else {
        if (isSendOrgKey) {
            Send("{Blind}{" orgkey "}")
        } else {
            Send("{" direction "}")
        }
    }
}

HandleCapsLock() {
    global isAltAndCapslock
    global isShiftAndCapslock
    
    if (GetKeyState("LAlt", "P")) {
        isAltAndCapslock := true
    } 
    else if (GetKeyState("LShift", "P")) {
        isShiftAndCapslock := true
    }
    else {
        isAltAndCapslock := false
        isShiftAndCapslock := false
        Send("{Blind}{LWin}")
    }
}

;------------------------------------.

F1::Send("#+s")

!w:: {
    global isAltAndCapslock
    HandleKeyPress("w", "!", "Up", isAltAndCapslock, false)
}
!a:: {
    global isAltAndCapslock
    HandleKeyPress("a", "!",  "Left", isAltAndCapslock, false)
}
!s:: {
    global isAltAndCapslock
    HandleKeyPress("s", "!",  "Down", isAltAndCapslock, false)
}
!d:: {
    global isAltAndCapslock
    HandleKeyPress("d", "!",  "Right", isAltAndCapslock, false)
}

*+w:: {
    global isShiftAndCapslock
    HandleKeyPress("w", "+", "Up", isShiftAndCapslock, true)
}
*+a:: {
    global isShiftAndCapslock
    HandleKeyPress("a", "+", "Left", isShiftAndCapslock, true)
}
*+s:: {
    global isShiftAndCapslock
    HandleKeyPress("s", "+", "Down", isShiftAndCapslock, true)
}
*+d:: {
    global isShiftAndCapslock
    HandleKeyPress("d", "+",  "Right", isShiftAndCapslock, true)
}

*vkF0:: {
    HandleCapsLock()
}
*CapsLock:: {
    HandleCapsLock()
}

~LAlt Up:: {
    global isAltAndCapslock
    Send("{Blind}{LAlt up}")
    isAltAndCapslock := false
}

~LShift Up:: {
    global isShiftAndCapslock
    isShiftAndCapslock := false
    Send("{Blind}{LShift up}")
}

```