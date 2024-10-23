<div dir="rtl">

## مقدمه
در این سند با ایجاد دسترسی رابط متنی (CLI) به میکروکنترلر از طریق معرفی یک تابع به فرابین و اجرای آن از طریق نرم افزار آشنا میشویم.

## فابجکت Function
اینکه کاربر بتواند توابع داخل کد خود را از طریق نرم افزار فرابین اجرا کند، یا اجرای آن را متوقف کند و ورودی هایی به آن بدهد و همچنین نتیجه اجرای آن را ببیند، امکانی است که آزادی عمل بسیاری به کاربر میدهد.
به عبارت دیگر، کاربر میتواند رفتارهای مورد نظر خود را در قالب یک تابع و با یک نام مشخص به فرابین معرفی کند. از اینجای کار به بعد میتواند از طریق رابط متنی، توابع معرفی شده را اجرا کرده و نتیجه اجرای آن را ببینید.
از این طریق کاربر یک دسترسی از جنس رابط متنی (CLI) به تمام بخش های داخل کد خود پیدا میکند.

فابجکت Function این امکان را برای کاربر فراهم میکند.
- کاربر میتواند تابع خود را به صورت Run To Completion و یا Looped معرفی کند.
- در رابط کاربری فرابین میتواند آنرا اجرا کند، روند اجرا را متوقف کند و یا اینکه به صورت کلی اجرای تابع را دیگر ادامه ندهد.
- این قابلیت وجود دارد که برای توابع آرگومانهای ورودی در نظر گرفته شده و در رابط کاربری این ورودی ها مقداردهی شود تا تابع با این مقادیر اجرا شود. 
- امکان اجرای همزمان چندین تابع توسط فرابین وجود دارد.

همچنین میتوان این توابع را به صورت Objective بر روی اشیاء دیگری در نرم افزار اجرا کرد. برای مثال فرض کنید توابعی برای تست LED بر روی برد خود نوشته اید. حال میتوانید توابع تعریف شده را بر روی هر یک از LED های موجود به فرابین معرفی کنید و سپس برای هر کدام از LEDهای روی برد خود، این توابع را به صورت مجزا اجرا کنید. این یک قابلیت بسیار مهم و اساسی در تست نرم افزارهای نهفته است. در این صورت در هنگام اجرای تابع، اشاره گر به LED مربوطه به عنوان ورودی به تابع داده میشود.

>[! ] در صورتی که شما کدنویس نهفته نیستید و تنها استفاده کننده از فرابین هستید (مانند مهندسان سیستم، مهندسان کنترل و تسترها) نیازی به مطالعه بخش های ابتدایی این سند ندارید. به بخش [کار با توابع در فرابین](#کار-با-توابع-در-فرابین) مراجعه کنید.

## نمای کلی
برای اینکه بتوانید از قابلیت Function در کد استفاده نمایید لازم است مراحل زیر را انجام دهید:
- با استفاده از API های کتابخانه فرابین، یک FunctionGroup بسازید.
- توابعی که کارهای مدنظر شما را پیاده سازی میکنند، داخل این FunctioGroup با کمک API های فرابین تعریف کنید.
- از طریق DictGroup این توابع را به فرابین معرفی کنید.
- در رابط کاربری فرابین، آرگومانهای ورودی توابع را بدهید و اجرای آنها را مدیریت کنید.

## ایجاد یک FunctionGroup و معرفی آن به فرابین

- یک فایل .c و یک هدر فایل .h بسازید. (پیشنهاد میشود برای این کار از Template موجود در کتابخانه فرابین استفاده کنید. تمام مراحل بعدی به صورت نمونه در آن انجام شده است.)
### فایل h 
- فایل faraabin.h را include کنید.
- با استفاده از ماکروی زیر پروتوتایپ function group خود را تعریف کنید.
</div>

```c
FARAABIN_FUNCTION_GROUP_PROTOTYPE_(<Name>);
```
<div dir="rtl">

### فایل c 
- فایل هدر را include کنید.
- با کمک ماکروی زیر نوع شیء را (در صورت Objective بودن توابع) معرفی کنید.
</div>

```c
FARAABIN_FUNCTION_GROUP_TYPE_DEF_(<Object Type Name>);
```
<div dir="rtl">

- در صورتی که توابع شیء گرا نیستند، باید در ورودی این ماکرو عبارت void* را بنویسید.
- در صورتی که توابع شیء گرا هستند، نام نوع شیء مربوطه را در ورودی این ماکرو بنویسید.

- توابع را با کمک ماکروی زیر تعریف کنید.
</div>

```c
FARAABIN_FUNCTION_(<FunctionGroup Name>, <FunctionName>, <Help>){


  FARAABIN_FUNCTION_END_();
}
```
<div dir="rtl">

-  در انتهای فایل c با استفاده از قالب زیر، تابع FunctionGroup را بسازید :
</div>

```c
FARAABIN_FUNCTION_GROUP_(<FunctionGroup Name>, <Help>) {

}
```
<div dir="rtl">

- با استفاده از  ماکروی زیر در بدنه تابع بالا، تک تک توابع را اضافه کنید :
</div>

```c
FARAABIN_FUNCTION_GROUP_ADD_(<FunctionGroup Name>, <Function Name>);
```
<div dir="rtl">

در این مرحله کار ساخت function group تمام شد. 

### مثال غیر شیء گرا
مثال زیر یک Function Group است که به صورت غیر شیء گرا ساخته شده است. فایلهای .c و هدر فایل به صورت جداگانه در زیر آورده شده اند.

- فایل هدر (فرض کنید نام این فایل test_fn.h باشد) :
</div>

```C
// Include necessary header files
#include "faraabin.h"

// Declare function group prtotype.
FARAABIN_FUNCTION_GROUP_PROTOTYPE_(TestFunctionGroup);

```
<div dir="rtl">

-  فایل test_fn.c :
</div>

```C
// Include necessary header files
#include "test_fn.h"

// If this group is objective, determine its object type.
FARAABIN_FUNCTION_GROUP_TYPE_DEF_(void*);

// Declare functions.

//Arguments: Function group name, Function name, string for helping users
FARAABIN_FUNCTION_(TestFunctionGroup, LOOP_BACK, "help") {

  int param;
	
  FARAABIN_Function_GetParam_(1, "%u", &param);
  
  FARAABIN_PrintfToFunction_("\r\nTestLoop: %u,", param);

  // Tag end of function declaration.
  FARAABIN_FUNCTION_END_();
}

FARAABIN_FUNCTION_LOOP_(TestFunctionGroup, WHILE, "help") {

  static int cnt = 0;
	
  FARAABIN_Function_LoopStartMs_(500) {
    
  cnt++;
  FARAABIN_PrintfToFunction_("\r\nTestWhile: %u", cnt);
    
    FARAABIN_Function_LoopEnd_();
  }

  // Tag end of function declaration.
  FARAABIN_FUNCTION_END_();
}

// Adding all functions to the function group.
FARAABIN_FUNCTION_GROUP_(TestFunctionGroup, "help") {

  FARAABIN_FUNCTION_GROUP_ADD_(TestFunctionGroup, LOOP_BACK);
  FARAABIN_FUNCTION_GROUP_ADD_(TestFunctionGroup, WHILE);	
}

```
<div dir="rtl">

### مثال شیء گرا
مثال زیر یک Function Group است که به صورت شیء گرا ساخته شده است. فایلهای .c و هدر فایل به صورت جداگانه در زیر آورده شده اند.

> در این مثال فرض میشود که برای کنترل یک Led یک شیء (struct) با نام sLed تعریف شده است و دو تابع fLed_On(sLed *me) و fLed_Off(sLed *me) بر روی آنها تعریف شده است. این توابع و اشیاء در فایل led.c و led.h تعریف شده اند.

- فایل هدر (فرض کنید نام این فایل led_ofn.h باشد) :
</div>

```C
// Include necessary header files
#include "faraabin.h"

// Declare function group prtotype.
FARAABIN_FUNCTION_GROUP_PROTOTYPE_(Led);

```
<div dir="rtl">

-  فایل .c :
</div>

```C
// Include necessary header files
#include "led_ofn.h"
#include "led.h"

// If this group is objective, determine its object type.
FARAABIN_FUNCTION_GROUP_TYPE_DEF_(sLed);

// Declare functions.

//Arguments: Function group name, Function name, string for helping users
FARAABIN_FUNCTION_(Led, ON, "help") {

  fLed_On(me);

  // Tag end of function declaration.
  FARAABIN_FUNCTION_END_();
}

FARAABIN_FUNCTION_(Led, OFF, "help") {

  fLed_Off(me);

  // Tag end of function declaration.
  FARAABIN_FUNCTION_END_();
}

// Adding all functions to the function group.
FARAABIN_FUNCTION_GROUP_(Led, "help") {

  FARAABIN_FUNCTION_GROUP_ADD_(Led, ON);
  FARAABIN_FUNCTION_GROUP_ADD_(Led, OFF);	
}

```
<div dir="rtl">

حال با استفاده از تابع FARAABIN_FunctionGroupType_Init_ باید FunctionGroup ساخته شده را به فرابین معرفی کنید. این تابع باید در بوت میکرو و تنها یکبار فراخوانی شود.
</div>

```C
#include "led_fn.h"

// Initialization function. (Call it once in your app)
int Init(void) {

  // Initialize corresponding function group.
  FARAABIN_FunctionGroupType_Init_(&Led);
	
}

```
<div dir="rtl">

## ایجاد یک نسخه از FunctionGroup غیر شیء گرا برای فرابین
تا اینجای کار، FunctionGroup تعریف شده برای فرابین معرفی شده است. حال میتوانیم یک نسخه از این گروه برای فرابین بسازیم.
از آنجایی که این گروه به صورت غیر شیء گرا تعریف شده است، تنها یک نسخه از آن میتوان ایجاد کرد.
برای ایجاد یک نسخه از FunctionGroup، باید مانند متغیر عمل کنیم. بدین معنی که در داخل یک DictGroup باید با استفاده از ماکروی زیر یک نسخه از این FunctionGroup بسازیم.
</div>

```c
FARAABIN_FUNCTION_GROUP_DICT_(<FunctionGroup Name>);
```
<div dir="rtl">

در کد زیر نحوه تعریف یک نسخه از این FunctionGroup نشان داده شده است.
</div>

```C
#include "faraabin.h"
#include "test_fn.h"

// Create dictionary group.
FARAABIN_DICT_GROUP_DEF_STATIC_(DictGroupFunction);

// Implement DictGroup function.
FARAABIN_DICT_GROUP_FUNC_(DictGroupFunction) {

  FARAABIN_FUNCTION_GROUP_DICT_(TestFunctionGroup);

  FARAABIN_DICT_GROUP_FUNC_END_;
}

// Initialization function. (Call it once in your app)
int Init(void) {

  // Initialize dictionary group.
  FARAABIN_DictGroup_Init_(&DictGroupFunction);

}

```
<div dir="rtl">

نسخه هایی که از این طریق ایجاد شده اند، در Explorer فرابین ذیل دسته بندی FunctionGroup نمایش داده میشوند.

## ایجاد چند نسخه از FunctionGroup شیء گرا برای فرابین
تا اینجای کار، FunctionGroup تعریف شده برای فرابین معرفی شده است. حال میتوانیم چندین نسخه از این گروه برای اشیاء مختلف فرابین بسازیم.
برای ایجاد نسخه های مختلف از این FunctionGroup، دقیقا مانند متغیر باید عمل کنیم.  بدین معنی که در داخل یک DictGroup باید با استفاده از ماکروی زیر چندین نسخه از این FunctionGroup بسازیم.
</div>

```c
FARAABIN_FUNCTION_GROUP_OBJECT_DICT_(<FunctionGroup Name>, <Object Name>);
```
<div dir="rtl">

در کد زیر نحوه تعریف چند نسخه از این FunctionGroup بر روی sLed های مختلف نشان داده شده است.
</div>

```C
#include "faraabin.h"
#include "led_ofn.h"

static sLed LED1;
static sLed LED2;

// Create dictionary group.
FARAABIN_DICT_GROUP_DEF_STATIC_(DictGroupFunction);

// Implement DictGroup function.
FARAABIN_DICT_GROUP_FUNC_(DictGroupFunction) {

  FARAABIN_FUNCTION_GROUP_OBJECT_DICT_(Led , LED1);
  FARAABIN_FUNCTION_GROUP_OBJECT_DICT_(Led , LED2);

  FARAABIN_DICT_GROUP_FUNC_END_;
}

// Initialization function. (Call it once in your app)
int Init(void) {

  // Initialize dictionary group.
  FARAABIN_DictGroup_Init_(&DictGroupFunction);

}

```
<div dir="rtl">

پس از این مراحل، در اولین اتصال برد به کامپیوتر، Function group شما به فرابین معرفی خواهد شد و میتوانید توابع داخل آنرا با ارسال دستور از طریق رابط کاربری اجرا کنید.

## کار با توابع در فرابین

برای اجرای یک تابع، بر روی آن کلیک راست کرده و از بخش function به موارد زیر دسترسی خواهید داشت:
- گزینه Run: برای اجرای توابعی که هیچ آرگومان ورودی ندارند.
- گزینه Run with parameter: برای اجرای توابعی که نیاز به ورودی دارند.
- گزینه Stop: برای توقف کامل اجرای توابع (برای مثال وقتی که تابع loop را اجرا کرده اید و میخواهید دیگر اجر نشود).
- گزینه Pause: برای توقف اجرای تابع (با قابلیت ادامه اجرا از همان نقطه توقف).
- گزینه Resume: برای اجرای تابع از نقطه توقف توسط Pause.

هنگامی که دستور اجرای یک تابع ارسال میشود، یک دستور از کامپیوتر به میکروکنترلر ارسال میشود، پس از دریافت این دستور، کتابخانه فرابین آن تابع را اجرا میکند.

روبروی هر تابع وضعیت اجرای آن به کاربر در explorer نمایش داده میشود.
پیام هایی که درون تابع برای فرابین ارسال میشوند، ذیل eventgroup خود توابع هستند. برای اینکه بتوانید این رخدادها را ببینید، باید بر روی تابع موردنظر right click کنید و با استفاده از Add to event box آنرا به یک event box الصاق کنید. البته در صورتی که تابع را از طریق بش اجرا کرده باشید، پیام های ارسالی در ذیل دستور اجرا نمایش داده میشوند.

<p align="center">
<img src="https://github.com/user-attachments/assets/dc9ec87a-cd54-40f3-a788-b4be54b360cc">
</p>

### اجرای توابع غیر شیء گرا
این توابع ذیل دسته بندی FunctionGroup در explorer فرابین قرار میگیرند. اسم دسته، همان نامی است که برای Function group خود در نظر گرفته بودید.
برای اجرا کافی است بر روی تابع موردنظر خود کلیک راست کنید:
- درصورتیکه تابع آرگومان ورودی نداشته باشد، Run را کلیک کنید. تابع شما اجرا میشود.
- چنانچه تابع موردنظر آرگومان ورودی بخواهد باید گزینه Run with parameter را انتخاب کنید و در پنجره باز شده، آرگومانهای ورودی خود را تایپ کنید.
- برای توقف اجرای تابع نیز میتوانید بر روی آن کلیک راست کنید و Stop را بزنید. زمانی که میکروکنترلر اجرای تابع را متوقف کند، وضعیت اجرای آن در فرابین نیز بروزرسانی میشود.

<p align="center">
<img src="https://github.com/user-attachments/assets/043f64f0-b63f-4370-8243-b0a7ea39e573">
</p>

علاوه بر اجرای توابع توسط Explorer در فرابین، شما میتوانید با کمک Bash این کار را انجام دهید. برای این کار باید از تابع Run در Bash فرابین استفاده نمایید. مثال زیر نحوه انجام این کار را نمایش میدهد.
 دقت کنید که برای توقف توابع looped میتوانید از ESC کیبورد و یا کلیک راست بر روی Bash و انتخاب Terminate استفاده کنید.

<p align="center">
<img src="https://github.com/user-attachments/assets/21aca730-3eaf-4549-9068-92212d0e063e">
</p>

### اجرای توابع شیء گرا
توابع شیءگرا نیز همانند توابع عادی اجرا میشوند اما در Explorer فرابین در دو نوع دسته بندی زیر قرار میگیرند:
- اگر تابع شیء گرا برروی یکی از فابجکتهای شناخته شده در فرابین تعریف شود (مثلا بر روی یک متغیر و یا کدبلاک و ...) ذیل همان فابجکت قرار میگیرد و میتواند در آن فابجکت توابع مربوطه را پیدا کنید.
- اگر این تابع برروی اشیا ناشناخته توسط فرابین تعریف شوند (مثلا بر روی sLed در مثالی که بیان شد)، در دسته بندی General در Explorer فرابین قرار میگیرند.

<p align="center">
<img src="https://github.com/user-attachments/assets/84252067-356a-4860-af86-7a7be5dcb703">
</p>

