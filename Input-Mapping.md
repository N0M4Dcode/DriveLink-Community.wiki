# EliteDrive V8M Input Mapping

Recorded analogue input measurements from the researched
V8M reference hardware.

These observations are not universal calibration guarantees.

## A1 - Lighting and washer

Arduino pin: 19

| Action | Observed ADC |
|---|---:|
| LightingFlash | 0 |
| LightingPush | 133 |
| WasherPush | 236 |
| WasherPull | 445 |

## A2 - Cruise control and ignition

Arduino pin: 20

| Action | Observed ADC |
|---|---:|
| CruiseSpeedMinus | 0 |
| CruiseSpeedPlus | 133 |
| CruiseCancel | 236 |
| CruiseResume | 342 |
| CruiseLimiter | 446 |
| CruiseSet | 753 |
| IgnitionStart | 846.2 |
| IgnitionOn | 933.4 |
| IgnitionOff | 999.7 |

## A3 - Indicators and Control Box button

Arduino pin: 21

| Action | Observed ADC |
|---|---:|
| ControlBoxButton | 19 |
| IndicatorRight | 644 |
| IndicatorLeft | 747 |
| IndicatorNeutral | 994 |

## A4 - Wiper positions

Arduino pin: 22

| Action | Observed ADC |
|---|---:|
| Wiper1X | 134 |
| WiperAuto | 736 |
| WiperLow | 846 |
| WiperHigh | 947 |
| WiperOff | 1001 |

## A5 - Wiper sensitivity and attachment detection

Arduino pin: 23

| Action | Observed ADC |
|---|---:|
| Sensitivity1 | 645 |
| Sensitivity2 | 747 |
| Sensitivity3 | 856 |
| Sensitivity4 | 958 |

ADC resolution: 10 bits.

- Measurements are not universal calibration thresholds.
- Shared analogue channels can obscure simultaneous inputs.
- Additional hardware revisions require independent measurement.
- This is not an exhaustive electrical pinout.

[Public source definition](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Hardware/EliteDrive/V8M/InputMapping.json)