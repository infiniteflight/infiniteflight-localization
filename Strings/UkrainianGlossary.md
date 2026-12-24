# Ukrainian (uk) translation: glossary and style guide

Agreed with the translator on 2026-12-24.

## Style

- Address the user formally: «ви» (lowercase), imperative «Натисніть», «Оберіть».
- Buttons and menu items use the infinitive: «Зберегти», «Скасувати», «Видалити».
- Sentence case, not English Title Case: «Показати історію порушень», not «Показати Історію Порушень». Strings that are uppercase in English (keys ending in `Upper`) stay uppercase.
- Keep placeholders exactly as in English: `{0}`, `{1:n0}`, `{0:#000}`. Never rename or translate them.
- Typography: quotes «…», dash — (with spaces), apostrophe ’ (U+2019): «пам’ять», «об’єкт».
- Length: equal to or shorter than English where possible. Strings that end up noticeably longer are listed in the PR.
- Plurals: the app has only two forms (1 / not 1), Ukrainian has three. For the "not 1" form, use a wording that works with any number, e.g. «Лівреї: {0}» instead of «{0} лівреї».
- Units stay as aviation abbreviations: kts, ft, ft/min, NM, °.
- Product and server names stay in English: Infinite Flight, Infinite Flight Pro, Casual, Training, Expert, SimBrief, IFATC.

## Sources

Terms checked against R. Hilchenko, «Англійсько-український словник авіаційних термінів» (2009, built on ICAO term collections), online at slovnyk.me/dict/engukr_aviation. Context checked against all existing translations in this repository.

## Kept in English

ATC, ATIS, HUD, ILS, VNAV, LNAV, VS, NOTAM, METAR, SID, STAR, XP, GPS, Pro.

## Terms

| English | Ukrainian | Notes |
|---|---|---|
| Air Traffic Control (full form) | управління повітряним рухом | short form: ATC |
| Air traffic controller / Controller | диспетчер | |
| ATC session | сесія ATC | |
| Pilot | пілот | |
| Aircraft / Airplane | літак | «повітряне судно» only where needed |
| Flight | політ | |
| Flight plan | план польоту | |
| Waypoint | точка маршруту | |
| Callsign | позивний | |
| Livery | ліврея | |
| Logbook | льотна книжка | |
| Grade | ранг | Infinite Flight pilot grade |
| Level (violation level) | рівень | «Порушення {0} рівня» |
| Violation | порушення | |
| Overspeed | перевищення швидкості | |
| Session | сесія | |
| Replay | повтор | |
| Scenario | сценарій | |
| Mission | місія | |
| Server | сервер | |
| Multiplayer / Online | мультиплеєр / онлайн | |
| Solo | соло | «FLY SOLO» → «ЛЕТІТИ СОЛО» |
| Scenery | сценерія | «Scenery Editor» → «Редактор сценерії» |
| Subscription | підписка | |
| Pushback / Auto Pushback | буксирування / автобуксирування | |
| Ground services | наземне обслуговування | |
| Taxi | руління | «запит на руління» |
| Runway | злітно-посадкова смуга, смуга | ЗПС where space is short (labels) |
| Takeoff | зліт | |
| Landing | посадка | |
| Approach | захід на посадку | |
| Final approach | посадкова пряма | |
| Go-around | друге коло, «піти на друге коло» | |
| Taxiway | рульова доріжка, РД | |
| Apron / Gate / Parking (stand) | перон / гейт / стоянка | |
| Holding short / hold short | очікування перед ЗПС | |
| Departure | виліт | |
| Arrival | прибуття | |
| ATC frequencies: Ground / Tower / Approach / Departure / Center / ATIS / Unicom | kept in English | radio communication in the app is in English |
| Frequency | частота | |
| Altitude | висота | |
| Heading | курс | |
| Airspeed | повітряна швидкість | |
| Ground speed | шляхова швидкість | |
| Vertical speed | вертикальна швидкість | |
| Autopilot / Autothrottle | автопілот / автомат тяги | |
| Flaps | закрилки | |
| Spoilers | інтерцептори | |
| Landing gear | шасі | |
| Trim | тример | |
| Throttle | тяга, важіль тяги | |
| Rudder | кермо напрямку | |
| Elevator | кермо висоти | |
| Aileron | елерон | |
| Brakes / Parking brake | гальма / стоянкове гальмо | |
| Beacon / Strobe / Nav / Landing / Taxi lights | проблисковий маяк / стробоскопи / навігаційні вогні / посадкові фари / рульові фари | |
| Reverse thrust | реверс тяги | |
| Pitch / Roll / Yaw | тангаж / крен / рискання | |
| Touchdown / Landing rate | торкання / вертикальна швидкість приземлення | |
| Transponder / Squawk | відповідач / код відповідача | |
| Stall | звалювання | |
| Fuel / Fuel dump | паливо / злив палива | |
| Weight and balance | маса й центрування | |
| Payload | комерційне завантаження | |
| Cockpit | кабіна | |
| Camera / Tower camera | камера / камера з вежі | |
| Warning (title) | увага | |
| Report / Reports (ATC) | рапорт / рапорти | |
| ON / OFF | УВІМК. / ВИМК. | |
| Weather / Wind / Visibility / Turbulence | погода / вітер / видимість / турбулентність | |
| Crosswind / Headwind / Tailwind / Gust | бічний / зустрічний / попутний вітер / порив | |
| Cloud ceiling | нижня межа хмар | |
| Ceiling / Floor (NOTAM airspace) | верхня межа / нижня межа | |
| Joystick / Axis | джойстик / вісь | |
| Leaderboard | таблиця лідерів | |
