# 多法域劳动赔偿计算引擎

## 使用说明

此文件定义了赔偿计算的精确规则，供 labor-agent 在计算赔偿时引用。
计算采用 JS/TS/Python 多语言伪代码表示，便于在不同环境下实现。

---

## CN (中国大陆) 赔偿计算

### 1. 经济补偿金 N

```python
def calculate_CN_economic_compensation(
    entry_date: date,      # 入职日期
    leave_date: date,      # 离职日期
    monthly_wages: list,   # 最近12个月工资列表
    local_avg_3x: float    # 本地区上年度职工月平均工资×3
) -> dict:
    # 计算工作年限
    total_days = (leave_date - entry_date).days
    years = total_days / 365.0
    
    # 年限折算（不足6个月=0.5，满6个月不足1年=1）
    full_years = int(years)
    remaining = years - full_years
    if remaining >= 0.5:
        calc_years = full_years + 1
    elif remaining > 0:
        calc_years = full_years + 0.5
    else:
        calc_years = full_years
    
    # 月平均工资
    avg_wage = sum(monthly_wages) / len(monthly_wages)
    
    # 上限封顶
    if avg_wage > local_avg_3x:
        avg_wage = local_avg_3x
        calc_years = min(calc_years, 12)  # 高收入者年限上限12年
    
    compensation = avg_wage * calc_years
    
    return {
        "years": round(calc_years, 1),
        "avg_wage": round(avg_wage, 2),
        "compensation": round(compensation, 2),
        "capped": avg_wage == local_avg_3x
    }
```

### 2. 违法解除赔偿金 2N

```python
def calculate_CN_wrongful_termination(**kwargs) -> float:
    n = calculate_CN_economic_compensation(**kwargs)
    return n["compensation"] * 2
```

### 3. 代通知金 (+1)

```python
# 适用于劳动合同法第40条情形（非过失性解除）
# 条件：单位未提前30日书面通知
notice_pay = monthly_wage  # 上一个月工资
```

### 4. 双倍工资（未签书面合同）

```python
def calculate_CN_double_wage(
    start_date: date,      # 实际用工日
    contract_signed: date | None,  # 合同签订日（None=一直未签）
    end_date: date,        # 离职日（或满1年）
    monthly_wage: float
) -> dict:
    if contract_signed:
        # 入职满1个月次日起至签订前1日
        eligible_start = start_date + timedelta(days=31)
        eligible_end = min(contract_signed - timedelta(days=1), start_date + timedelta(days=365))
    else:
        # 入职满1个月次日起至满1年前1日（最多11个月）
        eligible_start = start_date + timedelta(days=31)
        eligible_end = min(end_date, start_date + timedelta(days=365) - timedelta(days=1))
    
    eligible_months = max(0, (eligible_end.year - eligible_start.year) * 12 
                          + (eligible_end.month - eligible_start.month))
    eligible_months = min(eligible_months, 11)  # 法定上限11个月
    
    # 部分地区按实际工作天数计算
    total = monthly_wage * eligible_months
    
    return {
        "eligible_months": eligible_months,
        "monthly_wage": monthly_wage,
        "total_double_wage": round(total, 2)
    }
```

### 5. 加班费

```python
def calculate_CN_overtime(
    monthly_wage: float,
    overtime_hours: dict  # {"workday": h, "restday": h, "holiday": h}
) -> dict:
    # 月计薪天数 = 21.75天 (法定)
    base_hourly = monthly_wage / 21.75 / 8
    
    rates = {
        "workday": 1.5,   # 工作日延长
        "restday": 2.0,   # 休息日（如不能安排补休）
        "holiday": 3.0    # 法定节假日
    }
    
    details = {}
    total = 0
    for ot_type, hours in overtime_hours.items():
        amount = base_hourly * hours * rates[ot_type]
        details[ot_type] = {
            "hours": hours,
            "rate": rates[ot_type],
            "amount": round(amount, 2)
        }
        total += amount
    
    return {
        "base_hourly": round(base_hourly, 2),
        "details": details,
        "total_overtime": round(total, 2)
    }
```

### 6. 工伤待遇

```python
# 一次性伤残补助金（工伤保险基金支付）
disability_lump_sum = {
    1:  27,  # 一级: 27个月本人工资
    2:  25,
    3:  23,
    4:  21,
    5:  18,
    6:  16,
    7:  13,
    8:  11,
    9:  9,
    10: 7    # 十级: 7个月本人工资
}

# 伤残津贴（1-4级由工伤保险基金按月支付，5-6级由单位安排工作或支付）
disability_allowance_rate = {
    1: 0.90,
    2: 0.85,
    3: 0.80,
    4: 0.75,
    5: 0.70,  # 单位支付
    6: 0.60   # 单位支付
}

# 一次性工伤医疗补助金 + 一次性伤残就业补助金（5-10级解除/终止时）
# 具体金额由各省自行规定，以下为一般范围
```

### 7. 未休年休假工资

```python
def calculate_unused_annual_leave(
    unused_days: int,
    daily_wage: float
) -> float:
    return unused_days * daily_wage * 3  # 300%（含正常工资100%）
```

---

## US (美国) 赔偿计算

### Severance Pay (离职金)

```python
# 注意：美国联邦法律不强制要求离职金（severance pay）
# 以下为常见行业惯例
def typical_us_severance(
    base_salary: float,     # 年薪
    years_of_service: int,
    position_level: str     # "executive" | "manager" | "individual"
) -> dict:
    weekly_pay = base_salary / 52
    
    # 典型惯例：每工作年限 = 1-2周薪资
    rates = {
        "executive": 2.0,    # 2周/年
        "manager": 1.5,      # 1.5周/年
        "individual": 1.0    # 1周/年
    }
    
    weeks = years_of_service * rates.get(position_level, 1.0)
    minimum = 4  # 通常最少4周
    weeks = max(weeks, minimum)
    
    return {
        "weeks_of_pay": weeks,
        "total_severance": round(weekly_pay * weeks, 2),
        "note": "无法定要求，以上为行业惯例"
    }
```

### FLSA 加班费

```python
def calculate_us_overtime(
    hourly_rate: float,
    overtime_hours: float,  # 每周超40小时部分
    state_multiplier: float = 1.0  # 州法可能更高
) -> dict:
    federal_rate = 1.5
    effective_rate = max(federal_rate, state_multiplier)
    overtime_pay = hourly_rate * effective_rate * overtime_hours
    
    return {
        "hourly_rate": hourly_rate,
        "overtime_hours": overtime_hours,
        "multiplier": effective_rate,
        "overtime_pay": round(overtime_pay, 2)
    }
```

### WARN Act 赔偿

```python
# Worker Adjustment and Retraining Notification Act
# 适用：100+全职员工的企业
# 触发：工厂关闭 或 500+员工(或33%+50+员工)的大规模裁员
def calculate_warn_damages(
    affected_employees: int,
    avg_daily_pay: float,
    violation_days: int = 60  # 最多60天
) -> dict:
    # 每次违规赔偿 = 欠薪天数 × 平均日薪 × 受影响员工数
    # 违反：未提前60天通知
    total = violation_days * avg_daily_pay * affected_employees
    
    return {
        "violation_days": violation_days,
        "per_employee": round(violation_days * avg_daily_pay, 2),
        "total_liability": round(total, 2)
    }
```

---

## JP (日本) 赔偿计算

### 退职金

```python
# 退职金在劳动法上不是强制性的，但是普遍的企业惯例
def calculate_jp_taishokukin(
    base_salary: int,        # 基本给（月额）
    years_of_service: float,
    reason: str,             # "company" (会社都合) or "self" (自己都合)
    company_multiplier: float = 1.0  # 公司规定的系数
) -> dict:
    # 典型计算：基本给 × 勤続年数 × 支給率
    if reason == "company":
        rate = 1.2  # 会社都合通常更高
    else:
        rate = 0.8  # 自己都合较低
    
    amount = base_salary * years_of_service * rate * company_multiplier
    
    return {
        "base_salary": base_salary,
        "years": years_of_service,
        "rate": rate * company_multiplier,
        "taishokukin": round(amount)
    }
```

### 残業代

```python
def calculate_jp_overtime(
    monthly_wage: int,
    monthly_prescribed_hours: float = 173,  # 月平均所定労働時間（概算）
    normal_ot_hours: float = 0,       # 通常残業(月60h以内)
    excess_ot_hours: float = 0,       # 月60h超过部分
    late_night_hours: float = 0,      # 深夜(22-5时)
    holiday_hours: float = 0          # 法定休日
) -> dict:
    base_hourly = monthly_wage / monthly_prescribed_hours
    
    items = {}
    total = 0
    
    if normal_ot_hours > 0:
        amt = base_hourly * 1.25 * normal_ot_hours
        items["normal_ot"] = {"hours": normal_ot_hours, "rate": 1.25, "amount": round(amt)}
        total += amt
    
    if excess_ot_hours > 0:
        amt = base_hourly * 1.50 * excess_ot_hours  # 中小企業以外は1.50
        items["excess_ot"] = {"hours": excess_ot_hours, "rate": 1.50, "amount": round(amt)}
        total += amt
    
    if late_night_hours > 0:
        amt = base_hourly * 1.50 * late_night_hours  # 时间外+深夜=1.25+0.25=1.50
        items["late_night"] = {"hours": late_night_hours, "rate": 1.50, "amount": round(amt)}
        total += amt
    
    if holiday_hours > 0:
        amt = base_hourly * 1.35 * holiday_hours
        items["holiday"] = {"hours": holiday_hours, "rate": 1.35, "amount": round(amt)}
        total += amt
    
    return {
        "base_hourly": round(base_hourly),
        "breakdown": items,
        "total_overtime": round(total)
    }
```

---

## 通用工具函数

```python
def calculate_social_insurance_cn(monthly_wage: float, city_base: dict) -> dict:
    """计算五险一金"""
    floor = city_base["min"]  # 下限
    ceiling = city_base["max"]  # 上限
    base = max(floor, min(monthly_wage, ceiling))
    
    # 典型费率（以北京为例，各市不同）
    rates = {
        "pension":       {"employer": 0.16, "employee": 0.08},
        "medical":       {"employer": 0.098, "employee": 0.02},
        "unemployment":  {"employer": 0.005, "employee": 0.005},
        "injury":        {"employer": 0.004, "employee": 0},    # 浮动费率
        "maternity":     {"employer": 0.008, "employee": 0},
        "housing_fund":  {"employer": 0.12, "employee": 0.12}   # 5-12%区间
    }
    
    breakdown = {}
    total_employer = 0
    total_employee = 0
    
    for name, rate in rates.items():
        e_amt = base * rate["employer"]
        p_amt = base * rate["employee"]
        breakdown[name] = {"employer": round(e_amt, 2), "employee": round(p_amt, 2)}
        total_employer += e_amt
        total_employee += p_amt
    
    return {
        "base": base,
        "breakdown": breakdown,
        "total_employer": round(total_employer, 2),
        "total_employee": round(total_employee, 2),
        "take_home": round(monthly_wage - total_employee, 2)
    }
```
