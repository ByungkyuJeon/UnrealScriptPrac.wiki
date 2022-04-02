# Actor.uc



### Timer _(line 1935 ~ 2018)_

***

<br>

> **SetTimer** : 타이머 세팅

<br>

Definition : 
```UnrealScript
native(280) final function SetTimer(float InRate, optional bool inbLoop, optional Name inTimerFunc='Timer', optional Object inObj);
```

<br>

- 기본 타이머 함수 이름 : Timer
- InRate 이 0.f일 시 효율적으로 타이머 종료

<br>

***

<br>

> **ClearTimer** : 타이머 종료

<br>

Definition : 
```unrealscript
native final function ClearTimer(optional Name inTimerFunc='Timer', optional Object inObj);
```

<br>

- InRate 0.f로 SetTimer call 과 동치

<br>

***

<br>

> **ClearAllTimers** : 모든 타이머 한번에 종료

<br>

Definition : 
```unrealscript
native final function ClearAllTimers(optional Object inObj);
```

<br>

***

<br>

> **PauseTimer** : 지정 타이머 일시정지

<br>

Definition : 
```unrealscript
native final function PauseTimer( bool bPause, optional Name inTimerFunc='Timer', optional Object inObj );
```

<br>

***

<br>

> **IsTimerActive** : 타이머 활성 상태 체크

<br>

Definition : 
```unrealscript
native final function bool IsTimerActive(optional Name inTimerFunc='Timer', optional Object inObj);
```

<br>

***

<br>

> **GetTimerCount** : 지정 타이머의 현재 카운트 체크

<br>

Definition : 
```unrealscript
native final function float GetTimerCount(optional Name inTimerFunc='Timer', optional Object inObj);
```

<br>

- 활성 상태가 아닐 시 -1.f 반환

<br>

***

<br>

> **GetTimerRate** : 지정 타이머 Rate 

<br>

Definition : 
```unrealscript
native final function float GetTimerRate(optional name TimerFuncName = 'Timer', optional Object inObj);
```

<br>

- 활성 상태가 아닐 시 -1.f 반환

<br>

***

<br>

> **GetRemainingTimeForTimer** : 지정 타이머 남은 카운트 체크

<br>

Definition : 
```unrealscript
simulated final function float GetRemainingTimeForTimer(optional name TimerFuncName = 'Timer', optional Object inObj)
{
	local float Count, Rate;
	Rate = GetTimerRate(TimerFuncName,inObj);
	if (Rate != -1.f)
	{
		Count = GetTimerCount(TimerFuncName,inObj);
		return Rate - Count;
	}
	return -1.f;
}
```

<br>

- 활성 상태가 아닐 시 -1.f 반환

<br>

***

<br>

> **ModifyTimerTimeDilation** : 타이머 Dilation 변경

<br>

Definition : 
```unrealscript
native final function ModifyTimerTimeDilation( const name TimerName, const float InTimerTimeDilation, optional Object inObj );
```

<br>

***

<br>

> **ResetTimerTimeDilation** : 타이머 Dilation 1.f로 초기화

<br>

Definition : 
```unrealscript
native final function ResetTimerTimeDilation( const name TimerName, optional Object inObj );
```

<br>

***

<br>

# Sound