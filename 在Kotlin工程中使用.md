# 在Kotlin工程中使用

- [日期完整信息-CalendarInfo](#日期完整信息-CalendarInfo)
- [获取当前时间信息](#获取当前时间信息)
- [从毫秒时间戳中获取信息](#从毫秒时间戳中获取信息)
- [修改毫秒时间戳中的信息](#修改毫秒时间戳中的信息)
- [对毫秒时间戳进行格式化和反格式化](#对毫秒时间戳进行格式化和反格式化)
- [时间计算](#时间计算)

## 日期完整信息-CalendarInfo
```kotlin
data class CalendarInfo(
    // 农历年
    val lYear: Int,
    // 农历月
    val lMonth: Int,
    // 农历日
    val lDay: Int,
    // 生肖
    val animal: String,
    // 中文农历月
    val lMonthCn: String,
    // 中文农历日
    val lDayCn: String,
    // 公历年
    val cYear: Int,
    // 公历月
    val cMonth: Int,
    // 公历日
    val cDay: Int,
    // 干支年
    val gzYear: String,
    // 干支月
    val gzMonth: String,
    // 干支日
    val gzDay: String,
    // 是否是今天
    val isToday: Boolean,
    // 是否是闰月
    val isLeap: Boolean,
    // 当前日是一周中的第几天
    val nWeek: Int,
    // 中文星期
    val ncWeek: String,
    // 是否是节气
    val isTerm: Boolean,
    // 节气
    val term: String? = null
)
```

## 获取当前时间信息
```kotlin
import com.d10ng.datelib.*

// 获取当前时间戳，单位毫秒，eg：1666763250000
val timestamp = curTime

// 获取当前年份，eg：2022
val year = curYear

// 获取当前月份，1～12
val month = curMonth

// 获取当前日，1～31
val day = curDay

// 获取当前小时，0～23
val hour = curHour

// 获取当前分钟，0～59
val minute = curMinute

// 获取当前秒钟，0～59
val second = curSecond

// 获取当前毫秒，0～999
val ms = curMillisecond

// 获取当前年中的周数，例如2022-09-14为2022年第38周
val weekOfYear = curWeekOfYear

// 获取当前月中的周数，取月中的第一个周一开始算周数，例如2022-09-14为2022年9月第2周
val weekOfMonth = curWeekOfMonth

// 获取当前年中的天数，1～356
val dayOfYear = curDayOfYear

// 获取当前星期几，1～7，星期天为7
val yayOfWeek = curDayOfWeek

// 获取今天的日历信息
val info: CalendarInfo = curDayLunar
```

## 从毫秒时间戳中获取信息
```kotlin
import com.d10ng.datelib.*

// 毫秒时间戳 2022-09-14 18:00:21
val timestamp = 1663149621238L

// 获取时间戳中的年份，eg：2022
val year = timestamp.getDateYear()

// 获取时间戳中的月份，1～12
val month = timestamp.getDateMonth()

// 获取时间戳中的日，1～31
val day = timestamp.getDateDay()

// 获取时间戳中的小时，0～23
val hour = timestamp.getDateHour()

// 获取时间戳中的分钟，0～59
val minute = timestamp.getDateMinute()

// 获取时间戳中的秒钟，0～59
val second = timestamp.getDateSecond()

// 获取时间戳中的毫秒，0～999
val ms = timestamp.getDateMillisecond()

// 获取时间戳中的年中的周数，例如2022-09-14为2022年第38周
val weekOfYear = timestamp.getDateWeekOfYear()

// 获取时间戳中的月中的周数，取月中的第一个周一开始算周数，例如2022-09-14为2022年9月第2周
// isFirstMondayAsFirstWeek [Boolean] true: 取月中的第一个周一开始算周数，false: 取月的1号作为第一周
val weekOfMonth = timestamp.getDateWeekOfMonth(true)

// 获取时间戳中的年中的天数，1～356
val dayOfYear = timestamp.getDateDayOfYear()

// 获取时间戳中的星期几，1～7，星期天为7
val yayOfWeek = timestamp.getDateDayOfWeek()

// 获取时间戳中的的日历信息
val info = timestamp.getDateDayLunar()
```

## 修改毫秒时间戳中的信息
```kotlin
import com.d10ng.datelib.*

// 毫秒时间戳 2022-09-14 18:00:21
val timestamp = 1663149621238L
// 修改后的时间戳
var changeTimestamp = timestamp

// 修改时间戳中的年份
// > 如果输入时间戳的年份为闰年，月日刚好是2月29，修改年份不是闰年则回退一天，举例：输入时间=2020-02-29，修改年份为2021，输出时间=2021-02-28
changeTimestamp = timestamp.setDateYear(2021)


// 修改时间戳中的月份
// > 如果输入时间戳的月份的总天数与修改月份的总天数不一致，且刚好时间戳的日期在不一致的位置，则退到修改月份的最后一天，举例：输入时间=2020-03-31，修改月份为4月，输出时间=2022-04-30
changeTimestamp = timestamp.setDateMonth(12)

// 修改时间戳中的日
// > 仅能输入1～月最大天数，输入值不在允许范围时，将矫正到允许范围区间内。如：0 -> 1，32 -> 31
changeTimestamp = timestamp.setDateDay(24)

// 修改时间戳中的小时 24小时
// > 仅能输入小时 24小时，0～23，输入值不在允许范围时，将矫正到允许范围区间内
changeTimestamp = timestamp.setDateHour(3)

// 修改时间戳中的分钟
// > 仅能输入分钟，0～59，输入值不在允许范围时，将矫正到允许范围区间内
changeTimestamp = timestamp.setDateMinute(38)

// 修改时间戳的中秒钟
// > 仅能输入秒钟，0～59，输入值不在允许范围时，将矫正到允许范围区间内
changeTimestamp = timestamp.setDateSecond(56)

// 修改时间戳中的毫秒
// > 仅能输入毫秒，0～999，输入值不在允许范围时，将矫正到允许范围区间内
changeTimestamp = timestamp.setDateMillisecond(112)
```

## 对毫秒时间戳进行格式化和反格式化
```kotlin
import com.d10ng.datelib.*

// 毫秒时间戳 2022-09-14 18:00:21
val timestamp = 1663149621238L

// 格式化1
val pattern1 = "yyyy年MM月dd日 HH时mm分ss秒SSS毫秒 今年的第ww周 当前月的第W周 今年的第DDD天 星期E a hh"
// 输出："2022年09月14日 18时00分21秒238毫秒 今年的第38周 当前月的第2周 今年的第257天 星期3 PM 06"
val str1 = timestamp.toDateStr(pattern1)

// 格式化2
val pattern2 = "yyyy-MM-dd HH:mm:ss.SSS"
// 输出："2022-09-14 18:00:21.238"
val str2 = timestamp.toDateStr(pattern2)

// 反格式化
val otherTimestamp = str2.toDateLong(pattern2)
```

## 时间计算
```kotlin
import com.d10ng.datelib.*

// 验证字符串是否为特定格式的时间日期字符串
val isTimeStr = "2022-09-14 18:00:21".isDatetimeString("yyyy-MM-dd HH:mm:ss")

// 通过年月日时分秒毫秒来组装出一个时间戳
val timestampYMD = getDateBy(2022, 9, 14)
val timestampYMDHms = getDateBy(2022, 9, 14, 18, 0, 21)
val timestampYMDHmsS = getDateBy(2022, 9, 14, 18, 0, 21, 238)

// 获取距离某个时间戳指定日期间隔的时间戳
// 获取昨天的时间戳
val yesterdayTimestamp = getNextDate(-1)
// 获取明天的时间戳
val tomorrowTimestamp = getNextDate(1)
// 获取某个日期前两天的时间戳
val last2dayTimestamp = timestampYMDHmsS.getNextDay(-2)
// 获取某个日期后5天的时间戳
val next5dayTimestamp = timestampYMDHmsS.getNextDay(5)

// 获取某个月的总天数
val dayOfMonth = getDaysOfMonth(2022, 9)

// 判断时间戳是否为今天的
val isTodayTimestamp = timestampYMD.isToday()
// 判断时间戳是否为昨天的
val isYesterdayTimestamp = timestampYMD.isYesterday()

// 判断时间戳是否为今天的指定日期间隔的时间戳，例如判断 2022年9月1号的时间戳 是否为 今天2022年9月8号的时间戳 的 -7天
val isThatDay = timestampYMD.isNextDay(-7)

// 将本地时间转换成UTC时间
val utcTimestamp = timestampYMD.toUTCDate()
// 将UTC时间转换成本地时间
val localTimestamp = utcTimestamp.toLocalDate()
// UTC时间转化为指定timeZone时间
val customTimestamp = utcTimestamp.toCustomDate(8)

// 将两个毫秒时间戳之间的间隔转换成时间文本
// > hasDay [Boolean] 是否将天数独立出来，如 25:20:38 -> 1天 01:20:38，如果不够一天，那就只显示时分秒，如03:18:25
val diffText = dateDiffToString(1666776087000L, 1666634706000L, false)
```