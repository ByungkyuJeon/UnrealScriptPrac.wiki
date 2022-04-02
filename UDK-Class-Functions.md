# UDK Class Functions

***

## Actor.uc

### Timer _(line 1935 ~ 2018)_

1. **SetTimer** : 타이머 세팅

```
// Definition
native(280) final function SetTimer(float InRate, optional bool inbLoop, optional Name inTimerFunc='Timer', optional Object inObj);
```

- 기본 타이머 함수 이름 : Timer
- InRate 이 0.f일 시 효율적으로 타이머 종료

***

2. **ClearTimer** : 타이머 종료

```
// Definition
native final function ClearTimer(optional Name inTimerFunc='Timer', optional Object inObj);
```

- InRate 0.f로 SetTimer call 과 동치

***

3. **ClearAllTimers** : 모든 타이머 한번에 종료

```
// Definition
native final function ClearAllTimers(optional Object inObj);
```

***

4. **PauseTimer** : 지정 타이머 일시정지

```
// Definition
native final function PauseTimer( bool bPause, optional Name inTimerFunc='Timer', optional Object inObj );
```

***

5. **IsTimerActive** : 타이머 활성 상태 체크

```
// Definition
native final function bool IsTimerActive(optional Name inTimerFunc='Timer', optional Object inObj);
```

***

6. **GetTimerCount** : 지정 타이머의 현재 카운트 체크

```
// Definition
native final function float GetTimerCount(optional Name inTimerFunc='Timer', optional Object inObj);
```

- 활성 상태가 아닐 시 -1.f 반환

***

7. **GetTimerRate** : 지정 타이머 Rate 

```
// Definition
native final function float GetTimerRate(optional name TimerFuncName = 'Timer', optional Object inObj);
```

- 활성 상태가 아닐 시 -1.f 반환

***

8. **GetRemainingTimeForTimer** : 지정 타이머 남은 카운트 체크

```
// Definition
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

- 활성 상태가 아닐 시 -1.f 반환

***

9. **ModifyTimerTimeDilation** : 타이머 Rate 변경

```
// Definition
native final function ModifyTimerTimeDilation( const name TimerName, const float InTimerTimeDilation, optional Object inObj );
```

***

10. **ResetTimerTimeDilation** : 타이머 Rate 1.f로 초기화

```
// Definition
native final function ResetTimerTimeDilation( const name TimerName, optional Object inObj );
```

***