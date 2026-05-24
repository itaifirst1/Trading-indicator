# Trading-indicator
My first indicator that works on a simple orderflow system.

//@version=6
// =====================================================================
// Fabervaale OF Signal v6.0 — Indicator-only with optional Discord alerts
// Same signal logic as v5.9 strategy.
// Static alertcondition() blocks for normal TV alerts + dynamic alert() with
// Discord-webhook JSON payload (use "Any alert() function call" + Webhook URL).
// =====================================================================
indicator("Fabervaale OF Signal v6.0", "FOF v6.0", overlay=true,
     max_bars_back=1000, max_lines_count=500, max_labels_count=500, max_boxes_count=500)
autoAdapt    = input.bool(true, "Auto-adapt LTF/HTF/Profile/R",                  group="Adaptation")
profileBins  = input.int(40,   "Profile bins",                 minval=10, maxval=100, group="Volume Profile")
profileLenIn = input.int(120,  "Rolling profile bars (manual)",minval=20, maxval=500,  group="Volume Profile")
lvnPct       = input.float(40, "LVN threshold (% of POC vol)", minval=10, maxval=80,  group="Volume Profile") / 100.0
vaPct        = input.float(70, "Value Area %",                 minval=50, maxval=90,  group="Volume Profile") / 100.0
pocProxATR   = input.float(0.25,"POC/VA proximity (xATR)",     minval=0.05, step=0.05, group="Volume Profile")
ltfManual    = input.timeframe("1", "Lower TF for CVD (manual)",                 group="Order Flow / CVD")
cvdBaselineIn= input.int(20,   "CVD baseline lookback (manual)",                 group="Order Flow / CVD")
cvdZManual   = input.float(1.5,"CVD z-threshold (manual)",     minval=0.3, step=0.1, group="Order Flow / CVD")
useVolBurst  = input.bool(true, "Fallback: volume-burst aggression",              group="Order Flow / CVD")
volBurstMult = input.float(1.8, "Volume burst x avg",          minval=1.2, step=0.1, group="Order Flow / CVD")
enTrend      = input.bool(true, "1) Trend",                                       group="Setups")
enMR         = input.bool(true, "2) Mean-reversion",                              group="Setups")
enPOC        = input.bool(true, "3) POC retest",                                  group="Setups")
allowLong    = input.bool(true, "Allow Longs",                                    group="Setups")
allowShort   = input.bool(true, "Allow Shorts",                                   group="Setups")
forcePOCS1H  = input.bool(false,"Override: force POC-S on 1H",                    group="Per-TF Whitelist")
forceTrendS4H= input.bool(false,"Override: force TrendS on 4H+",                  group="Per-TF Whitelist")
useATRFloor  = input.bool(true, "ATR floor (relative)",                           group="Quality Filters")
atrFloorRatio= input.float(0.70,"Min ATR(14)/ATR(50) ratio",   minval=0.3, maxval=1.5, step=0.05, group="Quality Filters")
useConfScore = input.bool(true, "Confluence-score gating",                        group="Confluence")
minConfScore = input.int(4,    "Min confluence score (max 9)", minval=1, maxval=9,  group="Confluence")
useHTFBias   = input.bool(true, "Use HTF bias",                                   group="Risk")
htfManual    = input.timeframe("60", "HTF for bias (manual)",                     group="Risk")
biasEmaLen   = input.int(20,   "HTF EMA length",                                  group="Risk")
biasSlope    = input.int(3,    "Bias slope bars",                                 group="Risk")
stopBufTicks = input.int(2,    "Stop buffer (ticks)",                             group="Risk")
trendRRManual= input.float(1.5,"Target R-mult (manual)",       minval=0.5, step=0.25, group="Risk")
useMRPocTgt  = input.bool(true,"MR uses prev POC target",                         group="Risk")
discordEnable= input.bool(true, "Enable Discord-format alerts",                   group="Alerts")
useDiscordEmbed = input.bool(true, "Use Discord embed (vs plain content)",        group="Alerts")
chartSecs = timeframe.in_seconds(timeframe.period)
ltfRes  = not autoAdapt ? ltfManual : (chartSecs <= 900 ? "1" : chartSecs <= 3600 ? "5" : "15")
htfTF   = not autoAdapt ? htfManual : (chartSecs <= 300 ? "20" : chartSecs <= 900 ? "60" : chartSecs <= 3600 ? "240" : "D")
profileLen = not autoAdapt ? profileLenIn : (chartSecs <= 300 ? 240 : chartSecs <= 900 ? 120 : chartSecs <= 3600 ? 60 : 40)
cvdBase = not autoAdapt ? cvdBaselineIn : (chartSecs <= 300 ? 50 : cvdBaselineIn)
cvdZThresh = not autoAdapt ? cvdZManual : (chartSecs <= 300 ? 0.8 : chartSecs <= 900 ? 1.2 : chartSecs <= 3600 ? 0.8 : 1.2)
trendRR = not autoAdapt ? trendRRManual : (chartSecs <= 3600 ? 1.5 : 2.0)
is1H = chartSecs == 3600
is4HPlus = chartSecs > 3600
pocSAllowed   = enPOC   and (not is1H     or forcePOCS1H)
trendSAllowed = enTrend and (not is4HPlus or forceTrendS4H)
tick = syminfo.mintick
atr14 = ta.atr(14)
atr50 = ta.atr(50)
proxBuf = pocProxATR * atr14
atrFloorOK = not useATRFloor or (not na(atr50) and atr50 > 0 and atr14 / atr50 >= atrFloorRatio)
biasEma = request.security(syminfo.tickerid, htfTF, ta.ema(close, biasEmaLen), lookahead=barmerge.lookahead_off)
biasUp   = not useHTFBias or (not na(biasEma) and not na(biasEma[biasSlope]) and biasEma > biasEma[biasSlope])
biasDown = not useHTFBias or (not na(biasEma) and not na(biasEma[biasSlope]) and biasEma < biasEma[biasSlope])
biasStrongUp   = not na(biasEma) and not na(biasEma[10]) and biasEma > biasEma[10]
biasStrongDown = not na(biasEma) and not na(biasEma[10]) and biasEma < biasEma[10]
ltfSigned = request.security_lower_tf(syminfo.tickerid, ltfRes, close > open ? volume : close < open ? -volume : 0.0)
barDelta = 0.0
if array.size(ltfSigned) > 0
    for v in ltfSigned
        barDelta := barDelta + v
deltaMean = ta.sma(barDelta, cvdBase)
deltaStd  = ta.stdev(barDelta, cvdBase)
deltaZ    = deltaStd > 0 ? (barDelta - deltaMean) / deltaStd : 0.0
cvdBull   = deltaZ >  cvdZThresh and barDelta > 0
cvdBear   = deltaZ < -cvdZThresh and barDelta < 0
volAvg     = ta.sma(volume, 20)
volBurst   = volume > volAvg * volBurstMult
bodyBull   = close > open and (close - open) > (high - low) * 0.45
bodyBear   = close < open and (open - close) > (high - low) * 0.45
vbBull     = useVolBurst and volBurst and bodyBull
vbBear     = useVolBurst and volBurst and bodyBear
bullAgg = cvdBull or vbBull
bearAgg = cvdBear or vbBear
rollHi = ta.highest(high, profileLen)
rollLo = ta.lowest(low,   profileLen)
var array<float> bins = array.new_float(profileBins, 0.0)
var float pocPrice = na
var float vah      = na
var float val      = na
var array<float> lvnPrices = array.new_float(0)
if rollHi > rollLo and not na(rollHi) and not na(rollLo)
    binSize = (rollHi - rollLo) / profileBins
    array.fill(bins, 0.0)
    if binSize > 0
        for i = 0 to profileLen - 1
            h = high[i]
            l = low[i]
            v = volume[i]
            if not na(h) and not na(l) and not na(v) and v > 0
                loBin = math.max(0, math.min(profileBins-1, int((l - rollLo) / binSize)))
                hiBin = math.max(0, math.min(profileBins-1, int((h - rollLo) / binSize)))
                spanBins = hiBin - loBin + 1
                volPer = v / spanBins
                for j = loBin to hiBin
                    array.set(bins, j, array.get(bins, j) + volPer)
        maxV = 0.0
        maxI = 0
        for i = 0 to profileBins - 1
            vv = array.get(bins, i)
            if vv > maxV
                maxV := vv
                maxI := i
        pocPrice := rollLo + (maxI + 0.5) * binSize
        array.clear(lvnPrices)
        if maxV > 0
            for i = 1 to profileBins - 2
                vv  = array.get(bins, i)
                vL = array.get(bins, i-1)
                vR = array.get(bins, i+1)
                if vv > 0 and vv < maxV * lvnPct and vv <= vL and vv <= vR
                    array.push(lvnPrices, rollLo + (i + 0.5) * binSize)
        totalV = 0.0
        for i = 0 to profileBins - 1
            totalV := totalV + array.get(bins, i)
        targetV = totalV * vaPct
        accum = maxV
        lo = maxI
        hi = maxI
        while accum < targetV and (lo > 0 or hi < profileBins - 1)
            vLo = lo > 0 ? array.get(bins, lo-1) : -1.0
            vHi = hi < profileBins-1 ? array.get(bins, hi+1) : -1.0
            if vHi >= vLo
                hi := hi + 1
                accum := accum + math.max(0.0, vHi)
            else
                lo := lo - 1
                accum := accum + math.max(0.0, vLo)
        val := rollLo +  lo        * binSize
        vah := rollLo + (hi + 1)   * binSize
prevPOC = pocPrice[1]
prevVAH = vah[1]
prevVAL = val[1]
touchingLVN(barH, barL) =>
    hit = false
    if array.size(lvnPrices) > 0
        for p in lvnPrices
            if barL <= p and barH >= p
                hit := true
                break
    hit
nearLevel(level) =>
    not na(level) and low - proxBuf <= level and high + proxBuf >= level
lvnTouch  = touchingLVN(high, low)
pocNear   = nearLevel(pocPrice)
imbalUp   = not na(vah) and close > vah
imbalDown = not na(val) and close < val
valReclaim= not na(prevVAL) and low  < prevVAL and close > prevVAL
vahReject = not na(prevVAH) and high > prevVAH and close < prevVAH
cvdStrongBull = cvdBull and deltaZ > 2.5
cvdStrongBear = cvdBear and deltaZ < -2.5
longScore = 0
longScore := longScore + (biasUp ? 1 : 0)
longScore := longScore + (biasStrongUp ? 1 : 0)
longScore := longScore + (lvnTouch ? 1 : 0)
longScore := longScore + (pocNear ? 1 : 0)
longScore := longScore + (imbalUp ? 1 : 0)
longScore := longScore + (valReclaim ? 1 : 0)
longScore := longScore + (bullAgg ? 1 : 0)
longScore := longScore + (cvdStrongBull ? 1 : 0)
longScore := longScore + (vbBull ? 1 : 0)
shortScore = 0
shortScore := shortScore + (biasDown ? 1 : 0)
shortScore := shortScore + (biasStrongDown ? 1 : 0)
shortScore := shortScore + (lvnTouch ? 1 : 0)
shortScore := shortScore + (pocNear ? 1 : 0)
shortScore := shortScore + (imbalDown ? 1 : 0)
shortScore := shortScore + (vahReject ? 1 : 0)
shortScore := shortScore + (bearAgg ? 1 : 0)
shortScore := shortScore + (cvdStrongBear ? 1 : 0)
shortScore := shortScore + (vbBear ? 1 : 0)
scoreOK_L = not useConfScore or longScore  >= minConfScore
scoreOK_S = not useConfScore or shortScore >= minConfScore
trendLong  = enTrend       and biasUp   and imbalUp   and lvnTouch and bullAgg and scoreOK_L
trendShort = trendSAllowed and biasDown and imbalDown and lvnTouch and bearAgg and scoreOK_S
mrLong     = enMR and biasUp   and valReclaim and bullAgg and scoreOK_L
mrShort    = enMR and biasDown and vahReject and bearAgg and scoreOK_S
pocLong    = enPOC       and biasUp   and pocNear and bullAgg and scoreOK_L
pocShort   = pocSAllowed and biasDown and pocNear and bearAgg and scoreOK_S
anyLong  = trendLong  or mrLong  or pocLong
anyShort = trendShort or mrShort or pocShort
buySig  = anyLong  and allowLong  and atrFloorOK
sellSig = anyShort and allowShort and atrFloorOK
stopBuf   = stopBufTicks * tick
longStop  = low  - stopBuf
shortStop = high + stopBuf
longRisk  = close - longStop
shortRisk = shortStop - close
defLongTgt  = close + longRisk  * trendRR
defShortTgt = close - shortRisk * trendRR
mrLongTgt  = (useMRPocTgt and not na(prevPOC) and prevPOC > close) ? prevPOC : defLongTgt
mrShortTgt = (useMRPocTgt and not na(prevPOC) and prevPOC < close) ? prevPOC : defShortTgt
longTgt  = mrLong  ? mrLongTgt  : defLongTgt
shortTgt = mrShort ? mrShortTgt : defShortTgt
setupTagL = trendLong ? "TrendL" : mrLong ? "MR-L" : "POC-L"
setupTagS = trendShort ? "TrendS" : mrShort ? "MR-S" : "POC-S"
// ========== PLOTS ==========
plot(not na(pocPrice) ? pocPrice : na, "POC", color.new(color.orange, 0), 2, plot.style_linebr)
plot(not na(vah) ? vah : na, "VAH", color.new(color.gray, 30), 1, plot.style_linebr)
plot(not na(val) ? val : na, "VAL", color.new(color.gray, 30), 1, plot.style_linebr)
plot(useHTFBias ? biasEma : na, "HTF EMA", color.new(color.aqua, 50), 1)
plotshape(buySig,  "Buy",  shape.triangleup,   location.belowbar, color.lime, size=size.small, text="BUY")
plotshape(sellSig, "Sell", shape.triangledown, location.abovebar, color.red,  size=size.small, text="SELL")
var line slLine = na
var line tpLine = na
if buySig
    if not na(slLine)
        line.delete(slLine)
    if not na(tpLine)
        line.delete(tpLine)
    slLine := line.new(bar_index, longStop, bar_index + 10, longStop, color=color.red,   width=1, extend=extend.right)
    tpLine := line.new(bar_index, longTgt,  bar_index + 10, longTgt,  color=color.green, width=1, extend=extend.right)
if sellSig
    if not na(slLine)
        line.delete(slLine)
    if not na(tpLine)
        line.delete(tpLine)
    slLine := line.new(bar_index, shortStop, bar_index + 10, shortStop, color=color.red,   width=1, extend=extend.right)
    tpLine := line.new(bar_index, shortTgt,  bar_index + 10, shortTgt,  color=color.green, width=1, extend=extend.right)
// ========== ALERTS ==========
alertcondition(buySig,  "BUY signal",  "Fabervaale OF BUY {{ticker}} @ {{close}}")
alertcondition(sellSig, "SELL signal", "Fabervaale OF SELL {{ticker}} @ {{close}}")
buildDiscordMsg(isLong, entryPx, stopPx, tgtPx, tag) =>
    rMult = isLong ? (tgtPx - entryPx) / (entryPx - stopPx) : (entryPx - tgtPx) / (stopPx - entryPx)
    emoji = isLong ? "🟢" : "🔴"
    side  = isLong ? "BUY" : "SELL"
    color = isLong ? 65280 : 16711680
    entryStr = str.tostring(entryPx, format.mintick)
    stopStr  = str.tostring(stopPx, format.mintick)
    tgtStr   = str.tostring(tgtPx, format.mintick)
    rStr     = str.tostring(rMult, "#.##")
    tickerStr = syminfo.ticker
    tfStr     = timeframe.period
    msg = ""
    if useDiscordEmbed
        msg := '{"embeds":[{"title":"' + emoji + " " + side + " " + tickerStr + " (" + tfStr + ')",' +
             '"description":"Setup: **' + tag + '** | Entry: **' + entryStr + '**",' +
             '"color":' + str.tostring(color) + ',' +
             '"fields":[' +
               '{"name":"Stop","value":"' + stopStr + '","inline":true},' +
               '{"name":"Target","value":"' + tgtStr + '","inline":true},' +
               '{"name":"R:R","value":"1:' + rStr + '","inline":true}' +
             ']}]}'
    else
        msg := '{"content":"' + emoji + " **" + side + " " + tickerStr + "** (" + tfStr + ") | " +
             "Setup: " + tag + " | Entry: " + entryStr + " | Stop: " + stopStr + " | Target: " + tgtStr + " | R:R 1:" + rStr + '"}'
    msg
if buySig and discordEnable
    alert(buildDiscordMsg(true, close, longStop, longTgt, setupTagL), alert.freq_once_per_bar_close)
if sellSig and discordEnable
    alert(buildDiscordMsg(false, close, shortStop, shortTgt, setupTagS), alert.freq_once_per_bar_close)
// ========== STATUS TABLE ==========
if barstate.islast
    var table tbl = table.new(position.top_right, 2, 7, frame_color=color.gray, frame_width=1)
    table.cell(tbl, 0, 0, "FOF v6.0",              bgcolor=color.new(color.maroon, 40), text_color=color.white)
    table.cell(tbl, 1, 0, timeframe.period,        bgcolor=color.new(color.maroon, 40), text_color=color.white)
    table.cell(tbl, 0, 1, "POC")
    table.cell(tbl, 1, 1, str.tostring(pocPrice, format.mintick))
    table.cell(tbl, 0, 2, "VAH / VAL")
    table.cell(tbl, 1, 2, str.tostring(vah, format.mintick) + " / " + str.tostring(val, format.mintick))
    table.cell(tbl, 0, 3, "HTF bias")
    table.cell(tbl, 1, 3, biasUp ? "UP ↑" : biasDown ? "DOWN ↓" : "—", bgcolor=biasUp ? color.new(color.green, 70) : biasDown ? color.new(color.red, 70) : color.new(color.gray, 80))
    table.cell(tbl, 0, 4, "CVD bull/bear")
    table.cell(tbl, 1, 4, (cvdBull ? "BULL" : cvdBear ? "BEAR" : "neutral") + " (z=" + str.tostring(deltaZ, "#.##") + ")", bgcolor=cvdBull ? color.new(color.green, 70) : cvdBear ? color.new(color.red, 70) : color.new(color.gray, 80))
    table.cell(tbl, 0, 5, "Long score")
    table.cell(tbl, 1, 5, str.tostring(longScore) + "/9", bgcolor=longScore >= 4 ? color.new(color.green, 70) : color.new(color.gray, 80))
    table.cell(tbl, 0, 6, "Short score")
    table.cell(tbl, 1, 6, str.tostring(shortScore) + "/9", bgcolor=shortScore >= 4 ? color.new(color.red, 70) : color.new(color.gray, 80))
