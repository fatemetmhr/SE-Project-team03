# طراحی ویژگی: پنل نوبت‌های فوری پزشک 📱

یک ویژگی کوچک و فوکوسشده برای مدیریت سریع نوبت‌های اورژانسی. بیایید این را با جزئیات بسازیم:

## 1️⃣ الزامات و فلو کاری

```
نوبت فوری ثبت شود
        ↓
اعلان (نوتیفیکیشن) برای پزشک
        ↓
پزشک داشبورد فوری را باز کند
        ↓
لیست نوبت‌های فوری + بیمار
        ↓
پزشک: شروع / تاخیر / لغو / جابه‌جا
        ↓
وضعیت به‌روز + صفحه‌ی فوری پاک شود
```

## 2️⃣ UI/UX طراحی

```
┌─────────────────────────────────┐
│ ⚡ نوبت‌های فوری      🔔(2)    │
├─────────────────────────────────┤
│                                 │
│ 🔴 احمد علی  (۲۵ ساله، آقا)    │
│    زمان: ۱۴:۳۵ - ۵ دق پیش   │
│    شکایت: درد حاد سر              │
│    │ شروع  │ ۱۰ دق تاخیر  │ لغو│
│                                 │
│ 🟠 فاطمه احمدی (۴۰ ساله، خانم) │
│    زمان: ۱۴:۳۸ - ۲ دق پیش   │
│    شکایت: ضربه به پا              │
│    │ شروع  │ ۱۰ دق تاخیر  │ لغو│
│                                 │
└─────────────────────────────────┘
```

## 3️⃣ کد نمونه (React)

```javascript
import React, { useState, useEffect } from 'react';
import './UrgentAppointments.css';

export default function UrgentAppointments() {
  const [appointments, setAppointments] = useState([
    {
      id: 1,
      name: 'احمد علی',
      age: 25,
      gender: 'آقا',
      time: '14:35',
      complaint: 'درد حاد سر',
      priority: 'حیاتی',
      minutesWaiting: 5
    },
    {
      id: 2,
      name: 'فاطمه احمدی',
      age: 40,
      gender: 'خانم',
      time: '14:38',
      complaint: 'ضربه به پا',
      priority: 'بسیار فوری',
      minutesWaiting: 2
    }
  ]);

  const handleStart = (id) => {
    setAppointments(prev =>
      prev.map(apt =>
        apt.id === id ? { ...apt, status: 'درحال‌درمان' } : apt
      )
    );
    // API call to backend
  };

  const handleDelay = (id, minutes = 10) => {
    setAppointments(prev =>
      prev.map(apt =>
        apt.id === id ? { ...apt, status: 'معلق', delayMinutes: minutes } : apt
      )
    );
  };

  const handleCancel = (id) => {
    if (window.confirm('مطمئن هستید؟')) {
      setAppointments(prev => prev.filter(apt => apt.id !== id));
    }
  };

  const getPriorityColor = (priority) => {
    const colors = {
      'حیاتی': 'priority-red',
      'بسیار فوری': 'priority-orange',
      'فوری': 'priority-yellow'
    };
    return colors[priority] || 'priority-yellow';
  };

  return (
    <div className="urgent-container">
      <div className="header">
        <h2>⚡ نوبت‌های فوری</h2>
        <span className="badge">{appointments.length}</span>
      </div>

      <div className="appointments-list">
        {appointments.length === 0 ? (
          <p className="empty-state">نوبت فوری در حال‌حاضر وجود ندارد ✅</p>
        ) : (
          appointments.map(apt => (
            <div key={apt.id} className={`appointment-card ${getPriorityColor(apt.priority)}`}>
              
              <div className="patient-info">
                <h3>{apt.name}</h3>
                <span className="meta">{apt.age} ساله • {apt.gender}</span>
              </div>

              <div className="appointment-details">
                <p><strong>⏰ زمان:</strong> {apt.time} ({apt.minutesWaiting} دقیقه پیش)</p>
                <p><strong>📋 شکایت:</strong> {apt.complaint}</p>
                <p><strong>🚨 اولویت:</strong> {apt.priority}</p>
              </div>

              <div className="action-buttons">
                <button
                  className="btn btn-start"
                  onClick={() => handleStart(apt.id)}
                >
                  شروع
                </button>
                <button
                  className="btn btn-delay"
                  onClick={() => handleDelay(apt.id)}
                >
                  ⏸ ۱۰ دق
                </button>
                <button
                  className="btn btn-cancel"
                  onClick={() => handleCancel(apt.id)}
                >
                  لغو
                </button>
              </div>
            </div>
          ))
        )}
      </div>
    </div>
  );
}
```

## 4️⃣ استایل (CSS)

```css
.urgent-container {
  max-width: 500px;
  margin: 0 auto;
  padding: 16px;
  background: #f5f5f5;
  border-radius: 12px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 2px solid #e0e0e0;
}

.header h2 {
  margin: 0;
  font-size: 18px;
  color: #d32f2f;
}

.badge {
  background: #d32f2f;
  color: white;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.appointments-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.appointment-card {
  background: white;
  border-left: 4px solid #ff9800;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.appointment-card.priority-red {
  border-left-color: #d32f2f;
  background: #fff3e0;
}

.appointment-card.priority-orange {
  border-left-color: #ff9800;
}

.appointment-card.priority-yellow {
  border-left-color: #fbc02d;
}

.patient-info h3 {
  margin: 0 0 4px 0;
  font-size: 16px;
  color: #212121;
}

.meta {
  font-size: 12px;
  color: #666;
}

.appointment-details {
  margin: 12px 0;
  font-size: 13px;
  line-height: 1.6;
  color: #424242;
}

.appointment-details p {
  margin: 4px 0;
}

.action-buttons {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}

.btn {
  flex: 1;
  padding: 8px 12px;
  border: none;
  border-radius: 6px;
  font-size: 12px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-start {
  background: #4caf50;
  color: white;
}

.btn-start:active {
  background: #388e3c;
  transform: scale(0.98);
}

.btn-delay {
  background: #ff9800;
  color: white;
}

.btn-cancel {
  background: #e0e0e0;
  color: #666;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: #999;
  font-size: 14px;
}
```

## ✨ ویژگی‌های کلیدی

| ویژگی | توضیح |
|------|-------|
| **اعلان فوری** | نوتیفیکیشن صوتی/بصری عند ثبت نوبت فوری |
| **اولویت‌بندی** | رنگ‌کد براساس شدت (قرمز/نارنجی/زرد) |
| **اطلاعات سریع** | نام، سن، شکایت، زمان انتظار در یک نگاه |
| **اقدامات سریع** | 3 دکمه بزرگ: شروع، تاخیر، لغو |
| **UI موبایل‌محور** | دکمه‌های لمسی بزرگ، فونت خوانا، رت‌ال |
| **بدون معلومات اضافی** | فقط نوبت‌های فوری، کم حجاب‌و‌راز |

آیا می‌خواهید این طراحی را برای یک تکنولوژی خاص (React Native، Flutter، Vue) گسترش دهم؟




# طراحی ساده‌شده: نوبت‌های فوری پزشک 📱

## UI ساده

```
┌──────────────────────────────┐
│ ⚡ نوبت‌های فوری      (2)   │
├──────────────────────────────┤
│                              │
│ احمد علی • ۲۵ سال           │
│ شکایت: درد حاد سر              │
│ ⏰ ۱۴:۳۵                    │
│        [  بستن  ]           │
│                              │
│ فاطمه احمدی • ۴۰ سال        │
│ شکایت: ضربه به پا              │
│ ⏰ ۱۴:۳۸                    │
│        [  بستن  ]           │
│                              │
└──────────────────────────────┘
```

## کد نمونه (React)

```javascript
import React, { useState } from 'react';

export default function UrgentAppointments() {
  const [appointments, setAppointments] = useState([
    {
      id: 1,
      name: 'احمد علی',
      age: 25,
      complaint: 'درد حاد سر',
      time: '14:35'
    },
    {
      id: 2,
      name: 'فاطمه احمدی',
      age: 40,
      complaint: 'ضربه به پا',
      time: '14:38'
    }
  ]);

  const handleClose = (id) => {
    setAppointments(prev => prev.filter(apt => apt.id !== id));
  };

  return (
    <div style={styles.container}>
      <h2 style={styles.title}>⚡ نوبت‌های فوری ({appointments.length})</h2>

      {appointments.length === 0 ? (
        <p style={styles.empty}>بدون نوبت فوری</p>
      ) : (
        appointments.map(apt => (
          <div key={apt.id} style={styles.card}>
            <div>
              <p style={styles.name}>{apt.name} • {apt.age} سال</p>
              <p style={styles.complaint}>{apt.complaint}</p>
              <p style={styles.time}>⏰ {apt.time}</p>
            </div>
            <button
              onClick={() => handleClose(apt.id)}
              style={styles.button}
            >
              بستن
            </button>
          </div>
        ))
      )}
    </div>
  );
}

const styles = {
  container: {
    maxWidth: '400px',
    padding: '16px',
    fontFamily: 'Arial, sans-serif'
  },
  title: {
    fontSize: '18px',
    color: '#d32f2f',
    marginBottom: '16px'
  },
  card: {
    border: '1px solid #ddd',
    borderLeft: '4px solid #d32f2f',
    padding: '12px',
    marginBottom: '12px',
    borderRadius: '6px',
    display: 'flex',
    justifyContent: 'space-between',
    alignItems: 'flex-start'
  },
  name: {
    margin: '0 0 4px 0',
    fontWeight: 'bold',
    fontSize: '14px'
  },
  complaint: {
    margin: '4px 0',
    fontSize: '13px',
    color: '#666'
  },
  time: {
    margin: '4px 0',
    fontSize: '12px',
    color: '#999'
  },
  button: {
    padding: '6px 16px',
    background: '#d32f2f',
    color: 'white',
    border: 'none',
    borderRadius: '4px',
    cursor: 'pointer',
    fontSize: '12px',
    fontWeight: 'bold',
    whiteSpace: 'nowrap'
  },
  empty: {
    textAlign: 'center',
    color: '#999',
    padding: '40px 0'
  }
};
```

بس. دو عملیات:
- **دیدن**: لیست نوبت‌های فوری
- **بستن**: حذف نوبت بعد از اتمام

کافی است؟


```javascript
import React, { useState, useEffect, useRef } from 'react';

export default function UrgentAppointments() {
  const [urgentAppts, setUrgentAppts] = useState([
    { id: 1, name: 'احمد علی', age: 25, complaint: 'درد حاد سر', time: '14:35', patientId: 'P001' },
    { id: 2, name: 'فاطمه احمدی', age: 40, complaint: 'ضربه به پا', time: '14:38', patientId: 'P002' }
  ]);

  const [normalAppts, setNormalAppts] = useState([
    { id: 101, name: 'علی احمدی', age: 35, time: '15:00' },
    { id: 102, name: 'زهرا کریمی', age: 28, time: '15:30' }
  ]);

  const [isOnline, setIsOnline] = useState(navigator.onLine);
  const [errors, setErrors] = useState([]);
  const [pendingClose, setPendingClose] = useState(null); // برای دو لمس
  const tapCountRef = useRef({});

  // نظارت بر اتصال اینترنت
  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);

    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  // تشخیص خطاها
  const validateAppointment = (newAppt) => {
    const newErrors = [];

    // 1. چک نوبت تکراری
    const isDuplicate = urgentAppts.some(
      apt => apt.patientId === newAppt.patientId && apt.id !== newAppt.id
    );
    if (isDuplicate) {
      newErrors.push(`خطا: بیمار "${newAppt.name}" قبلاً نوبت فوری دارد`);
    }

    // 2. چک تداخل زمانی
    const appointmentStart = parseInt(newAppt.time.split(':')[0]) * 60 + parseInt(newAppt.time.split(':')[1]);
    const hasTimeConflict = [
      ...urgentAppts,
      ...normalAppts
    ].some(apt => {
      if (apt.id === newAppt.id) return false;
      const otherStart = parseInt(apt.time.split(':')[0]) * 60 + parseInt(apt.time.split(':')[1]);
      return Math.abs(appointmentStart - otherStart) < 15; // تداخل اگر کمتر از 15 دق فاصله باشد
    });

    if (hasTimeConflict) {
      newErrors.push(`خطا: تداخل زمانی با نوبت دیگر (${newAppt.time})`);
    }

    return newErrors;
  };

  // بستن نوبت با دو لمس
  const handleTap = (id) => {
    if (!isOnline) {
      setErrors(['❌ قطع اینترنت - نمی‌توان نوبت را بست']);
      return;
    }

    // اگر این اولین لمس است
    if (tapCountRef.current[id] === undefined) {
      tapCountRef.current[id] = 1;
      setPendingClose(id);

      // ریست بعد از 2 ثانیه
      setTimeout(() => {
        if (tapCountRef.current[id] === 1) {
          delete tapCountRef.current[id];
          setPendingClose(null);
        }
      }, 2000);

      return;
    }

    // اگر دومین لمس است
    if (tapCountRef.current[id] === 1) {
      tapCountRef.current[id] = 2;

      // تایید بستن
      setUrgentAppts(prev => prev.filter(apt => apt.id !== id));
      delete tapCountRef.current[id];
      setPendingClose(null);
      setErrors([]); // پاک کردن خطاهای قبلی
    }
  };

  // درجا چک کردن خطاها در صورتی که نوبت جدید اضافه شود
  const checkErrors = () => {
    const allErrors = [];
    urgentAppts.forEach(apt => {
      const aptErrors = validateAppointment(apt);
      allErrors.push(...aptErrors);
    });
    return allErrors;
  };

  useEffect(() => {
    const currentErrors = checkErrors();
    if (currentErrors.length > 0) {
      setErrors(currentErrors);
    }
  }, [urgentAppts, normalAppts]);

  return (
    <div style={styles.container}>
      {/* وضعیت اینترنت */}
      <div style={{ ...styles.status, background: isOnline ? '#e8f5e9' : '#ffebee' }}>
        <span>{isOnline ? '🟢 آنلاین' : '🔴 آفلاین'}</span>
      </div>

      {/* نمایش خطاها */}
      {errors.length > 0 && (
        <div style={styles.errorBox}>
          {errors.map((err, i) => (
            <p key={i} style={styles.errorText}>{err}</p>
          ))}
        </div>
      )}

      {/* نوبت‌های فوری */}
      <div style={styles.section}>
        <h2 style={styles.title}>⚡ نوبت‌های فوری ({urgentAppts.length})</h2>

        {urgentAppts.length === 0 ? (
          <p style={styles.empty}>بدون نوبت فوری</p>
        ) : (
          urgentAppts.map(apt => (
            <div
              key={apt.id}
              style={{
                ...styles.card,
                background: pendingClose === apt.id ? '#fff9c4' : 'white',
                border: pendingClose === apt.id ? '2px solid #ff9800' : '1px solid #ddd'
              }}
            >
              <div>
                <p style={styles.name}>{apt.name} • {apt.age} سال</p>
                <p style={styles.complaint}>{apt.complaint}</p>
                <p style={styles.time}>⏰ {apt.time}</p>
              </div>
              <button
                onClick={() => handleTap(apt.id)}
                disabled={!isOnline}
                style={{
                  ...styles.button,
                  opacity: isOnline ? 1 : 0.5,
                  cursor: isOnline ? 'pointer' : 'not-allowed',
                  background: pendingClose === apt.id ? '#ff9800' : '#d32f2f'
                }}
              >
                {pendingClose === apt.id ? '✓ تایید' : 'بستن'}
              </button>
            </div>
          ))
        )}
      </div>

      {/* نوبت‌های عادی - جدا نگه داشتن */}
      <div style={styles.section}>
        <h3 style={styles.normalTitle}>📋 نوبت‌های عادی ({normalAppts.length})</h3>
        <div style={styles.normalList}>
          {normalAppts.map(apt => (
            <div key={apt.id} style={styles.normalCard}>
              <span>{apt.name}</span>
              <span style={styles.time}>{apt.time}</span>
            </div>
          ))}
        </div>
      </div>

      {/* نکات راهنما */}
      <div style={styles.hint}>
        <p>💡 دو بار روی "بستن" بزنید برای تایید</p>
      </div>
    </div>
  );
}

const styles = {
  container: {
    maxWidth: '400px',
    margin: '0 auto',
    padding: '12px',
    fontFamily: 'Arial, sans-serif',
    background: '#fafafa'
  },
  status: {
    padding: '8px 12px',
    borderRadius: '6px',
    fontSize: '12px',
    marginBottom: '12px',
    textAlign: 'center',
    fontWeight: 'bold'
  },
  errorBox: {
    background: '#ffebee',
    border: '1px solid #ef5350',
    borderRadius: '6px',
    padding: '12px',
    marginBottom: '12px'
  },
  errorText: {
    margin: '6px 0',
    fontSize: '12px',
    color: '#c62828',
    lineHeight: '1.4'
  },
  section: {
    marginBottom: '16px'
  },
  title: {
    fontSize: '16px',
    color: '#d32f2f',
    margin: '0 0 12px 0',
    fontWeight: 'bold'
  },
  normalTitle: {
    fontSize: '14px',
    color: '#666',
    margin: '0 0 8px 0',
    fontWeight: 'bold'
  },
  card: {
    border: '1px solid #ddd',
    borderLeft: '4px solid #d32f2f',
    padding: '12px',
    marginBottom: '10px',
    borderRadius: '6px',
    display: 'flex',
    justifyContent: 'space-between',
    alignItems: 'flex-start',
    gap: '12px'
  },
  name: {
    margin: '0 0 4px 0',
    fontWeight: 'bold',
    fontSize: '13px'
  },
  complaint: {
    margin: '4px 0',
    fontSize: '12px',
    color: '#666'
  },
  time: {
    margin: '4px 0',
    fontSize: '12px',
    color: '#999'
  },
  button: {
    padding: '8px 14px',
    background: '#d32f2f',
    color: 'white',
    border: 'none',
    borderRadius: '4px',
    cursor: 'pointer',
    fontSize: '12px',
    fontWeight: 'bold',
    whiteSpace: 'nowrap',
    minWidth: '60px',
    transition: 'all 0.2s'
  },
  empty: {
    textAlign: 'center',
    color: '#999',
    padding: '20px 0',
    fontSize: '12px'
  },
  normalList: {
    background: 'white',
    borderRadius: '6px',
    overflow: 'hidden'
  },
  normalCard: {
    display: 'flex',
    justifyContent: 'space-between',
    padding: '10px 12px',
    borderBottom: '1px solid #f0f0f0',
    fontSize: '12px',
    color: '#666'
  },
  hint: {
    background: '#e3f2fd',
    border: '1px solid #90caf9',
    borderRadius: '6px',
    padding: '8px 12px',
    textAlign: 'center',
    fontSize: '11px',
    color: '#1565c0',
    margin: '12px 0 0 0'
  }
};
```

## ✅ حالت‌های خطا و مرزها

| مورد | حل |
|------|-----|
| **نوبت تکراری** | چک `patientId` - جلوگیری از دو نوبت فوری برای یک بیمار |
| **تداخل زمانی** | چک 15 دقیقه‌ای قبل و بعد - هشدار برخورد |
| **قطع اینترنت** | دکمه غیرفعال + پیام ❌ |
| **جدایی نوبت‌های عادی** | بخش جداگانه - هیچ اثری روی نوبت‌های عادی |
| **دو لمس** | لمس اول = آماده‌سازی (رنگ نارنجی) + 2 ثانیه انتظار، لمس دوم = تایید |

کافی است؟


تمام مستندات و کدها آماده شد! خلاصه‌ای از آنچه ایجاد کردم:

## 📦 فایل‌های ایجاد شده

### 1. **تست‌ها** (`tests/urgent-appointments.test.js`)
- 10 تست یکپارچه با React Testing Library
- پوشش کامل AC-1 تا AC-6
- شامل سناریوهای مرزی (duplicate، conflict، offline)

### 2. **Backend کامل**
- **`models.js`**: مدل‌های Patient، Doctor، Appointment، Log
- **`api-spec.js`**: مستندات 4 endpoint با مثال‌های کامل
- **`routes.js`**: پیاده‌سازی تمام APIها با validation
- **`server.js`**: سرور Express با middleware و error handling

### 3. **مستندات**
- **`ARCHITECTURE.md`**: معماری کامل با دیاگرام‌ها، SQL queries، استراتژی کش، امنیت
- **`README.md`**: راهنمای جامع استفاده، API، مدل داده، راه‌اندازی

## ✅ چک‌لیست نهایی

- [x] معیارهای پذیرش (6 معیار)
- [x] تست‌های قابل اجرا (10 تست)
- [x] طراحی backend (معماری کامل)
- [x] API specification (4 endpoint با جزئیات)
- [x] مدل داده (PostgreSQL schemas)
- [x] پیاده‌سازی routes (Express.js)
- [x] سرور اصلی (با middleware)
- [x] مستندات معماری (دیاگرام‌ها + SQL)
- [x] راهنمای استفاده

## 🚀 آماده برای اجرا

```bash
# تست‌ها
npm test

# Backend
cd backend && npm start
```

همه چیز آماده است برای استقرار و توسعه بیشتر!

### also too many files has been attached here