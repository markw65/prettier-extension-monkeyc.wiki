Here's a table showing text/data sizes for all the open source projects I've configured for testing purposes.

The projects are [listed here](https://github.com/markw65/monkeyc-optimizer/blob/main/test/projects.js#L9,L302); hopefully the mapping from these names to the projects is reasonably clear.

The table headings are
* garminO0/O2: Text/Data size when built with vanilla Garmin tools, at O0 or O2
* optO0/O2: Text/Data size when built with the prettier optimizer, and O0 or O2

Some projects don't build at O2 for a variety of reasons (eg at O2, the compiler crashes on me.foo, but accepts self.foo). Some projects only build at O2 with the prettier optimizer enabled (eg because the prettier optimizer replaces "me" with "self").

Some projects don't build at all without the prettier optimizer. Eg using the same variable name in nested scopes became an error in monkey c a year or so ago, and some of the projects haven't been updated. The optimizer fixes such cases by renaming the inner variables. In other cases, the manifest refers to things like "round_watch" or "square_watch" etc. Again older compilers accepted this, but newer ones do not. The prettier Optimizer removes such names from the manifest, to enable the projects to build.

|name|garminO0-text|garminO0-data|optO0-text|optO0-data|garminO2-text|garminO2-data|optO2-text|optO2-data|
|---|---|---|---|---|---|---|---|---|
|mike_polatoglou-moonphase|2109|823|2005|823|2067|823|2026|823|
|obagot-connectiq-hict|14435|4513|10951|2714|13909|4308|10828|2706|
|villagehymn-marklaying|10257|2410|8604|2266|9385|2338|8408|2266|
|30Wedge-SwagginNumerals|2155|1031|1907|977|null|null|null|null|
|DeCaPa-MyBigDate|3706|1031|3416|1031|3566|1031|3303|1031|
|HanSolo-digital|11026|2148|9435|2132|10154|2132|9445|2132|
|HerrRiebmann-Stretch|14244|2868|13669|2740|13402|2748|13217|2740|
|HookyQR-TidyField|5943|1352|5265|1352|5482|1352|5225|1352|
|HookyQR-TidyWatch|22093|4038|21156|3982|21395|4038|20854|3982|
|Laverlin-Yet-Another-Sailing-App|30153|5777|26205|5560|27971|5737|26607|5560|
|Laverlin-Yet-Another-WatchFace|22509|6130|21765|6091|null|null|null|null|
|OliverHannover-Aviatorlike|32318|4014|28638|3830|29966|3810|28144|3810|
|01-other-screen-size|686|689|596|689|594|689|591|689|
|03-ciq1-vs-ciq2|744|748|654|748|654|748|651|748|
|2048-ish|8670|1931|7966|1691|8122|1675|7903|1675|
|Arkanoid|3331|1296|2618|1136|2706|1096|2541|1088|
|FlappyBird|3895|1361|3228|1129|3277|1129|3177|1129|
|BinaryEleganceHR|4855|1684|4466|1612|4611|1620|4397|1612|
|TrainAsONE-trainasone-connectiq|16350|5689|15498|5288|null|null|null|null|
|CryptoWidget|3086|1501|2920|1501|2942|1501|2923|1501|
|adamml-tempo-trainer|2676|1189|2601|1173|2560|1173|2530|1173|
|simple-battery|2406|1083|2195|1083|2171|1083|2130|1083|
|alanfischer-hassiq|9253|2504|8852|2496|8862|2504|8674|2496|
|HBGM|4252|1095|4096|1095|3905|1095|3880|1095|
|MFFWatch|923|673|914|673|832|673|832|673|
|antirez-iqmeteo|7483|1652|6125|1652|6557|1652|6036|1652|
|antonioasaro-GARMIN-AMD_Watchface|2018|803|1924|803|1847|803|1837|803|
|antonioasaro-Garmin-Antonio_SMS|3610|1458|3276|1450|3392|1458|3165|1450|
|WebRequestGlance|1400|964|1258|964|1249|964|1205|964|
|WebRequestMultiple|1429|948|1319|948|1289|948|1281|948|
|axl13-PowerAdjuster|5159|1252|4882|1228|4772|1212|4698|1212|
|blaskovicz-garmin-nest-camera-control|18972|7554|16932|7231|null|null|17098|7231|
|iq|3184|1280|2845|1216|2788|1296|2761|1296|
|cedric-dufour-connectiq-app-glidersk|111636|13789|103641|13413|106104|13413|103351|13397|
|cedric-dufour-connectiq-app-towplanesk|105750|13528|98978|13072|101924|13064|99665|13056|
|chanezgr-IQwprimebal|2237|1066|2069|1058|2154|1058|2039|1058|
|MyBus|8351|2942|7635|2902|7783|2942|7519|2902|
|clementbarthes-GarminCogDisplay|4396|1138|4250|1138|4086|1138|4034|1138|
|creacominc-connectiq-PowerField|18442|3707|17807|3651|16599|3675|16286|3651|
|creacominc-connectiq-PowerFieldTests|20962|4806|20226|4734|18342|4496|17974|4480|
|danielsiwiec-fitnessTimer|4565|1598|4300|1598|4225|1598|4193|1598|
|danielsiwiec-tabataTimer|2816|1104|2603|1080|2537|1080|2507|1080|
|danielsiwiec-waypoints-app|2568|1622|2394|1622|2360|1622|2347|1622|
|Lap average vertical speed|982|728|967|728|931|728|923|728|
|darrencroton-Snapshot|5896|1420|5469|1420|5574|1420|5355|1420|
|darrencroton-SnapshotHR|4769|1139|4024|1139|4416|1139|3897|1139|
|darrencroton-SnapshotRHR|6789|1348|5997|1092|6153|1092|5903|1092|
|darrencroton-SnapshotWatch|10097|1724|8821|1540|8977|1524|8553|1524|
|IoTWatch|993|767|952|767|883|767|883|767|
|IoTWatch2|1950|915|1826|915|1854|915|1757|915|
|IoTWatchEH|4772|1725|4440|1725|4361|1725|4235|1725|
|dazey77-Horizontal-speedo-rep|11026|1831|8270|1759|null|null|null|null|
|dbcm-KISSFace|8085|1645|7012|1581|7459|1645|7033|1581|
|Open Weather Widget|12991|2836|11304|2820|null|null|null|null|
|dkappler-kraken|7825|2140|6192|2112|null|null|null|null|
|dmuino-HMFields|4144|1001|3567|993|3634|1001|3446|993|
|big-digital|6376|1596|5819|1549|5787|1549|5589|1549|
|simple-analog|3440|1036|2773|877|null|null|2715|877|
|simple-digital|1564|763|1508|763|1433|763|1419|763|
|zen-digital|5632|1401|5083|1354|5034|1354|4830|1354|
|ebolefeysot-CIQ_PcvVo2max|629|755|573|736|604|755|550|736|
|fjbenitog-bike-simulator|31362|6054|28120|5773|null|null|null|null|
|fjbenitog-digital-watch-cas10|8596|2226|7567|2194|7828|2202|7508|2194|
|fmercado-telemeter|1130|811|1066|803|1051|811|1033|803|
|lidar-theremin|2779|1252|2657|1148|2639|1148|2610|1148|
|DanceDanceGarmin|1967|984|1882|984|1749|984|1747|984|
|TypedFace|3994|1834|3795|1754|3834|1754|3789|1754|
|strava-api|6646|2399|6539|2383|6209|2413|6197|2413|
|gcormier9-GRun|17037|3172|15429|3068|15809|3068|14774|3068|
|gimportexportdevs-gimporter|6389|1823|6264|1823|6202|1823|6183|1823|
|grafstrom-ORun|7577|1500|6480|1436|6941|1436|6434|1436|
|hakonrossebo-FootballFixtures|14030|6599|12847|6242|null|null|null|null|
|SensorViz|8590|1570|7716|1546|8192|1570|7664|1546|
|ShowAllInfos|10450|4222|9587|4198|null|null|null|null|
|SimpleWaF|733|624|649|624|625|624|618|624|
|haraldh-SunCalc|11904|2919|11050|2643|10920|2679|10596|2627|
|imgrant-AuxHR|3059|1533|2789|1406|null|null|null|null|
|imgrant-FlexiRunner|7312|1554|5988|1554|null|null|5873|1554|
|jensws80-JSClock|8808|1811|7543|1811|8183|1811|7422|1811|
|joakim-ribier-ftw-garmin|10864|2912|9453|2904|9972|2896|9429|2888|
|joergsteinkamp-Simplog|9396|876|8168|868|8706|876|8079|868|
|Flashlight|1080|863|1073|863|1012|863|1012|863|
|15 Minute View Data Field.OLD|486|605|486|605|427|605|427|605|
|15MinTimeDF|669|633|665|633|594|633|590|633|
|HalfKMDistDF|288|606|288|606|274|606|274|606|
|DayShift|7991|1060|7331|1060|7503|1060|6929|1060|
|LeftHand Watchface - Forerunner|4583|1170|4512|1170|4273|1170|4213|1170|
|LeftHand Watchface - Round|4583|1170|4512|1170|4273|1170|4213|1170|
|LeftHand Watchface|5201|1227|5104|1227|4870|1227|4784|1227|
|Flashlight Widget|739|682|739|682|683|682|683|682|
|jonasbcdk-CleanSteps|4832|1400|4448|1400|4552|1400|4443|1400|
|landnavapp-LandNavApp|8027|1434|7645|1434|null|null|7563|1434|
|lcj2-ciq_binarywatch|2537|1139|2374|1139|2433|1139|2330|1139|
|lcj2-ciq_monkeyfuel|2475|1019|2240|955|2328|955|2235|955|
|lukasz-duda-NormalizedPoolDistance|1419|1215|1366|1167|1358|1207|1322|1167|
|matco-badminton|22535|5760|20309|5427|20939|5577|null|null|
|matmuc-SportMonitor|35931|5277|30302|5074|31902|5093|29926|5058|
|matthiasmullie-connect-iq-datafield-calories-equivalent|2509|2263|2509|2263|2461|2263|2461|2263|
|activity_view|12000|2473|10767|2425|11224|2425|10701|2425|
|miss-architect-garmin-squash|10544|2824|9404|2704|9370|2728|9062|2704|
|myneur-HeartRateRunner|7636|1247|6759|1239|null|null|6645|1239|
|myneur-late|29648|4093|28120|4093|28516|4093|27561|4093|
|okdar-smartarcs|17303|3992|14970|3744|16011|3840|14481|3728|
|psjo-arcsin|8879|915|7423|915|8640|915|7317|915|
|psjo-darktimes|4523|1585|3956|1585|4110|1585|3855|1585|
|psjo-dotter|11124|1067|10467|1067|10939|1067|10362|1067|
|psjo-felt|6965|940|5738|940|6540|940|5644|940|
|ravenfeld-Connect-IQ-DataField-BackToHome|6822|1623|5966|1623|5944|1623|5855|1623|
|ravenfeld-Connect-IQ-DataField-GPS|1692|726|1377|726|1414|726|1324|726|
|ravenfeld-Connect-IQ-DataField-Speed|2316|727|1895|727|1978|727|1872|727|
|ravenfeld-Connect-IQ-Widget-Compass|3539|1168|2987|1160|2950|1168|2932|1160|
|rexMingla-low-battery-mode|8957|3428|8212|3291|null|null|null|null|
|rgergely-polesteps|1861|931|1794|915|1762|915|1743|915|
|rgrellmann-connectiq-bergsteigen-app|17564|4827|16434|4763|16043|4747|15749|4747|
|samuelmr-garmin-abouttime|8247|1895|7671|1823|7888|1791|7625|1791|
|seajay-ColourHR|3176|738|3049|738|2841|738|2839|738|
|simonl-ciq-RollingAverage|5351|1447|4912|1311|5057|1311|4780|1311|
|simonmacmullen-activity-widget|2258|840|1831|832|1947|840|1769|832|
|simonmacmullen-instrument-panel|4301|1110|3677|1062|3748|1062|3584|1062|
|sixtop-Watch-Face-Garmin|3521|1209|3478|1209|3222|1209|3214|1209|
|BinaryElegance|3077|1322|2939|1274|2935|1274|2892|1274|
|spikyjt-SailingTimer|7459|1837|7016|1741|6951|1749|6733|1741|
|srwalter-garmin-tesla|17772|4032|16854|3968|16888|4000|16596|3968|
|sunpazed-garmin-flags|5935|1592|5746|1552|5909|1552|5834|1552|
|sunpazed-garmin-mickey|12753|978|12456|954|12522|954|12406|954|
|sunpazed-garmin-nyan-cat|10118|1974|9579|1814|9860|1814|9561|1814|
|sunpazed-garmin-waketest|2874|998|2478|974|2537|974|2401|974|
|thekr1s-garmin_wordclock|13060|2756|12672|2660|12693|2660|12556|2660|
|tobiaslj-TrendPace|3718|1807|3231|1759|3554|1759|3121|1759|
|toomasr-8-min-abs|6818|3199|6616|3183|6498|3095|6455|3095|
|toskaw-ImageNotify|3041|989|2818|989|2784|989|2744|989|
|travisvitek-connectiq_laps_datafield|5005|1927|4959|1927|4806|1919|4790|1919|
|SleepGarmin-watch|11507|3025|10692|2945|10690|2961|10418|2945|
|MotorcycleFBSide|7711|1765|6493|1621|6868|1621|6444|1621|
|voseldop-timeless|27712|4960|24947|4840|25649|4856|24624|4840|
|warmsound-crystal-face|24818|4922|22988|4746|23261|4746|22721|4746|
|werkkrew-ciq-orange-theory|26871|5804|25717|5589|25175|5605|24815|5589|
|zbraniecki-ultitimer|13692|3255|12925|3175|12939|3191|12621|3175|
|harryonline-emergencyinfo|6605|1619|6107|1611|6045|1619|5828|1611|
|harryonline-fortune-quote|6842|3009|6566|3009|6547|3009|6488|3009|
|harryonline-timerwidget|7240|2217|6828|2217|6759|2217|6708|2217|
|nz_brian-HiVisRunField|12460|2872|10539|2253|11458|2664|10268|2253|
|nz_brian-garmin.watch.analogplus|4932|1145|4534|1121|4572|1121|4442|1121|
|ravenfeld-Connect-IQ-App-Timer|16932|3934|15415|3793|16107|3862|15446|3793|
|ciq|null|null|9756|3098|null|null|9793|3103|
|OliverHannover-Formula_1|null|null|16284|1723|null|null|16196|1723|
|alexphredorg-ConnectIqSailingApp|null|null|37990|7747|null|null|35644|7747|
|douglasr-connectiq-logo-analog|null|null|6970|1389|null|null|6856|1381|
|fhdeutschmann-ZuluTime|null|null|5590|2233|null|null|5539|2233|
|monkeymusic|null|null|7578|2423|null|null|7449|2423|
|GenericAntPlusHeartRateField|null|null|6551|2251|null|null|6401|2243|
|bluetooth-mesh-sample|null|null|36878|9041|null|null|36269|9041|
|imgrant-EnergyExpenditureField|null|null|912|771|null|null|883|771|
|imgrant-RunningEconomyField|null|null|2049|893|null|null|1999|893|
|kolyuchii-TravelCalc|null|null|446|626|null|null|423|626|
|kopa-BikersField|null|null|3850|1066|null|null|3827|1066|
|kopa-RunnersField|null|null|4492|1129|null|null|4461|1129|
|BinarySystem|null|null|16900|3200|null|null|16845|3184|
|TriathlonDuathlonAquathlon|null|null|17157|3984|null|null|17286|3984|
|matthiasmullie-connect-iq-datafield-accurate-pace|null|null|6976|1163|null|null|6858|1163|
|pedlarstudios-WordOfTheDay|null|null|9055|2941|null|null|8687|2941|
|rain-dl-DayRound|null|null|9976|2736|null|null|9775|2720|
|roelofk-HeartRateRunner|null|null|5290|1140|null|null|5250|1140|
|cadence|null|null|4961|1294|null|null|4820|1294|
|elevation|null|null|5057|1311|null|null|4914|1311|
|hr|null|null|4961|1293|null|null|4820|1293|
|pace|null|null|5129|1324|null|null|4986|1324|
|power|null|null|4961|1296|null|null|4820|1296|
|speed|null|null|5107|1320|null|null|4964|1320|
|sunpazed-garmin-ciqsummit17|null|null|2821|1097|null|null|2749|1097|
|sunpazed-garmin-drawaa|null|null|3891|998|null|null|3795|998|
|sunpazed-garmin-oz|null|null|2275|884|null|null|2210|884|
|sunpazed-garmin-polybug|null|null|2223|836|null|null|2146|836|
|sunpazed-garmin-vangogh|null|null|2392|884|null|null|2319|884|
|SleepGarmin-watch2|null|null|12884|4816|null|null|null|null|
|victornottat-garmin-trimp-perhour|null|null|1719|1094|null|null|1699|1094|
|Trimp|null|null|1792|934|null|null|1740|934|
|Meditate|null|null|49745|15398|null|null|49429|15382|
|DailyStatsWithTimeFace|null|null|5104|1331|null|null|4790|1331|
