
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>نظام التجارة والإدارة</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101827;color:#fff;font-family:Arial,sans-serif}
header{background:#172438;padding:20px;text-align:center}
main{max-width:700px;margin:auto;padding:16px}
.card{background:#1d2b40;padding:18px;border-radius:12px;margin:14px 0}
input,button{width:100%;padding:13px;margin:7px 0;border-radius:8px;border:1px solid #43536a;font-size:16px}
input{background:#fff;color:#111}
button{background:#16865c;color:white;border:0;font-weight:bold}
.secondary{background:#34445b}
h2{color:#5bd6a0}
.item{padding:12px;border-bottom:1px solid #43536a}
#app{display:none}
small{color:#b8c5d5}
</style>
</head>
<body>
<header>
<h2>نظام التجارة والإدارة</h2>
<small>إدارة أعمالك من مكان واحد</small>
</header>

<main>
<section id="auth" class="card">
<h2>تسجيل الدخول</h2>
<input id="email" type="email" placeholder="البريد الإلكتروني">
<input id="password" type="password" placeholder="كلمة المرور">
<button onclick="login()">تسجيل الدخول</button>
<button class="secondary" onclick="signup()">إنشاء حساب جديد</button>
<p id="authMsg"></p>
</section>

<section id="app">
<div class="card">
<h2>لوحة الإدارة</h2>
<p id="userInfo"></p>
<button class="secondary" onclick="logout()">تسجيل الخروج</button>
</div>

<div class="card" id="companyCard">
<h2>إنشاء الشركة</h2>
<input id="companyName" placeholder="اسم الشركة أو المحل">
<button onclick="createCompany()">إنشاء الشركة</button>
</div>

<div class="card" id="workCard" style="display:none">
<h2>إدارة العملاء</h2>
<input id="customerName" placeholder="اسم العميل">
<input id="customerPhone" placeholder="رقم الهاتف">
<input id="customerAddress" placeholder="العنوان">
<button onclick="addCustomer()">إضافة العميل</button>
<button class="secondary" onclick="loadCustomers()">تحديث قائمة العملاء</button>
<div id="customers"></div>
</div>
<p id="appMsg"></p>
</section>
</main>

<script type="module">
import { createClient } from
'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm';

const URL='https://bbswtfjorcosccjfgqxz.supabase.co';
const KEY='sb_publishable_IygHlcf2HqUi62KRnLVbtg_jylDy72M';
const db=createClient(URL,KEY);

let organizationId=null;

const el=id=>document.getElementById(id);
const message=(id,msg)=>el(id).textContent=msg;

async function showSession(){
 const {data:{session}}=await db.auth.getSession();
 if(session){
  el('auth').style.display='none';
  el('app').style.display='block';
  message('userInfo',session.user.email);
  await loadOrganization();
 }else{
  el('auth').style.display='block';
  el('app').style.display='none';
 }
}

window.signup=async()=>{
 const email=el('email').value.trim();
 const password=el('password').value;
 if(!email||password.length<6){
  message('authMsg','أدخل البريد وكلمة مرور من 6 أحرف على الأقل');
  return;
 }
 const {error}=await db.auth.signUp({email,password});
 message('authMsg',error?error.message:'تم التسجيل. تحقق من بريدك الإلكتروني إذا طُلب منك ذلك.');
};

window.login=async()=>{
 const email=el('email').value.trim();
 const password=el('password').value;
 const {error}=await db.auth.signInWithPassword({email,password});
 if(error){message('authMsg',error.message);return;}
 message('authMsg','تم تسجيل الدخول');
 await showSession();
};

window.logout=async()=>{
 await db.auth.signOut();
 organizationId=null;
 await showSession();
};

async function loadOrganization(){
 const {data,error}=await db.from('memberships')
 .select('organization_id, organizations(name)')
 .limit(1);

 if(error){message('appMsg',error.message);return;}

 if(data&&data.length){
  organizationId=data[0].organization_id;
  el('companyCard').style.display='none';
  el('workCard').style.display='block';
  await loadCustomers();
 }else{
  organizationId=null;
  el('companyCard').style.display='block';
  el('workCard').style.display='none';
 }
}

window.createCompany=async()=>{
 const name=el('companyName').value.trim();
 if(!name){message('appMsg','اكتب اسم الشركة أولاً');return;}

 const {data,error}=await db.rpc('create_organization',{p_name:name});
 if(error){message('appMsg',error.message);return;}

 organizationId=data;
 message('appMsg','تم إنشاء الشركة بنجاح');
 await loadOrganization();
};

window.addCustomer=async()=>{
 if(!organizationId)return;
 const name=el('customerName').value.trim();
 if(!name){message('appMsg','اكتب اسم العميل');return;}

 const {error}=await db.from('customers').insert({
  organization_id:organizationId,
  name,
  phone:el('customerPhone').value.trim(),
  address:el('customerAddress').value.trim()
 });

 if(error){message('appMsg',error.message);return;}

 el('customerName').value='';
 el('customerPhone').value='';
 el('customerAddress').value='';
 message('appMsg','تمت إضافة العميل');
 await loadCustomers();
};

window.loadCustomers=async()=>{
 if(!organizationId)return;
 const {data,error}=await db.from('customers')
 .select('id,name,phone,address')
 .eq('organization_id',organizationId)
 .order('created_at',{ascending:false});

 if(error){message('appMsg',error.message);return;}

 el('customers').innerHTML='';
 data.forEach(c=>{
  const div=document.createElement('div');
  div.className='item';
  div.textContent=c.name+' — '+(c.phone||'بدون هاتف');
  el('customers').appendChild(div);
 });
};

db.auth.onAuthStateChange(()=>setTimeout(showSession,0));
showSession();
</script>
</body>
</html>
