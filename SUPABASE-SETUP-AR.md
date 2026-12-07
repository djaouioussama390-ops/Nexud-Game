# إعداد تسجيل الدخول في NEXUS GAMES (Supabase)

## الملفات
- `index.html`: واجهة الموقع ونظام تسجيل الدخول.
- `supabase-config.js`: تضع فيه Project URL و anon/publishable key.
- `_headers`: ترويسات الحماية.
- `admin.html` و `content.json`: لوحة إدارة المحتوى وبياناته.

## 1) إنشاء مشروع Supabase
1. افتح https://supabase.com/ وأنشئ حساباً ثم مشروعاً جديداً.
2. من لوحة المشروع افتح Project Settings ثم API.
3. انسخ Project URL و anon / publishable key.
4. افتح `supabase-config.js` واستبدل القيمتين:
   - `https://YOUR_PROJECT_ID.supabase.co`
   - `YOUR_SUPABASE_ANON_OR_PUBLISHABLE_KEY`
5. لا تستخدم `service_role` أو `secret key` في الموقع إطلاقاً.

## 2) تفعيل البريد وكلمة المرور
1. من Supabase افتح Authentication ثم Sign In / Providers.
2. تأكد أن Email مفعّل.
3. اترك تأكيد البريد الإلكتروني مفعلاً للحماية.
4. من Authentication ثم URL Configuration أضف رابط موقعك إلى Site URL و Redirect URLs.
   مثال أثناء الاختبار: `http://localhost:5500/**`
   وبعد النشر: `https://YOUR-DOMAIN/**`

## 3) تفعيل Google Login
1. من Google Cloud Console أنشئ مشروعاً وفعّل OAuth consent screen.
2. أنشئ OAuth Client ID من نوع Web application.
3. في Authorized redirect URIs ضع عنوان Callback الذي يعرضه Supabase في:
   Authentication > Sign In / Providers > Google.
   شكله عادة: `https://YOUR_PROJECT_ID.supabase.co/auth/v1/callback`
4. انسخ Google Client ID و Client Secret إلى إعداد Google Provider في Supabase.
5. فعّل Google Provider واحفظ.
6. أضف رابط موقعك النهائي إلى Authorized JavaScript origins في Google Cloud، وأضفه أيضاً إلى Redirect URLs في Supabase.

## 4) النشر والاختبار
ارفع الملفات الأربعة الأساسية مع `supabase-config.js` إلى استضافة الموقع. اختبر:
- إنشاء حساب ببريد إلكتروني.
- وصول رسالة تأكيد البريد.
- تسجيل الدخول والخروج.
- استعادة كلمة المرور.
- تسجيل الدخول عبر Google.

## ملاحظات أمنية
- مفاتيح anon / publishable مصممة لتكون ظاهرة في المتصفح؛ أمان البيانات يعتمد على سياسات RLS عند إضافة جداول خاصة بالمستخدمين.
- لا تضع أبداً service_role أو secret key في ملفات HTML أو JavaScript.
- هذه النسخة تستخدم Supabase Auth فقط ولا تنشئ جدولاً عاماً لبيانات المستخدمين، ولا تخزن كلمات المرور بنفسها.
- إعدادات Google OAuth لا يمكن إكمالها تلقائياً؛ تحتاج بيانات OAuth من حساب Google Cloud الخاص بك.
