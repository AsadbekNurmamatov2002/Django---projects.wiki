  ## Login

>-       py -m venv myvenv
>-       myvenv\Scripts\activate.bat
>-       py -m pip install Django
>-       django-admin --version
>-       django-admin startproject authentication
>-       cd authentication
>-       py manage.py runserver
>-       CTRL+C
>-       py manage.py startapp mylogin
>-       code .

>     INSTALLED_APPS =[
>        'mylogin.Apps.MyloginConfig',
>      ] 

>     LOGIN_REDIRECT_URL = 'dashboard'
>     LOGIN_URL = 'login'
>     LOGOUT_URL = 'logout'
dashboard, login, logout lar bular (myalogin>urls.py) ichidagi url nome shu name ga nima yozgan bo'lsak shuni shu yerga quyamiz misol uchun.
>      urlpatterns = [
>       path('login/', auth_views.LoginView.as_view(), name='login'),
>       path('logout/', auth_views.LogoutView.as_view(), name='logout'),
>       path('', views.dashboard, name='dashboard'),
>      ]
        __ LOGIN_REDIRECT_URL__ Muvaffaqiyatli logindan keyin foydalanuvchini qaysi URL manziliga yo'naltirish kerakligini Djangoga aytadi
           agar so'rovda keyingi parametr mavjud bo'lmasa

         __LOGIN_URL__ Foydalanuvchini tizimga kirishga yoʻnaltirish uchun URL manzili (masalan, login_required yordamida koʻrishlar
         dekorativ)
          __LOGOUT_URL__ Foydalanuvchini tizimdan chiqishga yoʻnaltirish uchun URL

>      from django.urls import path, include
>
>      urlpatterns = [
>       path('admin/', admin.site.urls),
>       path('',include('mylogin.urls')),
>      ]


Biz ushbu bo'limni foydalanuvchilarga kirishga ruxsat berish uchun Django autentifikatsiya tizimidan foydalanib boshlaymiz
. Biz foydalanuvchi tizimga kirish uchun quyidagi amallarni bajaradigan ko'rinish yaratamiz:
- Foydalanuvchiga kirish formasini taqdim eting
- Shaklni yuborgan foydalanuvchi tomonidan taqdim etilgan foydalanuvchi nomi va parolni oling
- Ma'lumotlar bazasida saqlangan ma'lumotlarga nisbatan foydalanuvchini autentifikatsiya qilish
- Foydalanuvchining faolligini tekshiring
- Foydalanuvchini veb-saytga kiriting va autentifikatsiya qilingan seansni boshlang
Biz kirish formasini yaratishdan boshlaymiz.
Hisob ilovalari katalogida yangi forms.py faylini yarating va unga quyidagi qatorlarni qo'shing


__mylogin>forms.py__


>      from django import forms
>      from django.contrib.auth.models import User
>
>
>      class LoginForm(forms.Form):
>          username=forms.CharField()
>          password=forms.CharField(widget=forms.PasswordInput)
>
>      class UserRegistrForm(forms.ModelForm):
>           password=forms.CharField(label='password', widget=forms.PasswordInput)
>           password2=forms.CharField(label='password tekshiring', widget=forms.PasswordInput)
>           class Meta:
>               model=User
>               fields=['username', 'first_name', 'email']
>
>           def clean_password2(self):
>                cd =self.changed_data
>                if cd['password']!=cd['pasword2']:
>                   raise forms.ValidationError('Passwor uxshasemas!')
>                return  cd['password2']    

__mylogin>views.py__

>         from django.shortcuts import render,redirect
>         from django.http import HttpResponse
>         from django.contrib.auth import authenticate, login,logout
>         from .forms import LoginForm, UserRegistrForm
>         # Create your views here.
>
>         def user_login(request):
>            if request.method=='POST':
>               form=LoginForm(request.POST)
>               if form.is_valid():
>                   cd=form.cleaned_data
>                   user=authenticate(request, username=cd['username'], password=cd['password'])
>                   if user is not None:
>                       login(request,user)
>                       return HttpResponse('login yahshi bajarildi')
>                   else:
>                       return HttpResponse('nimadir xato!')
>               else:
>                   return HttpResponse('xato code!')
>            else:
>               form=LoginForm()
>            return render(request, 'login.html', {'form':form})

__mylogin>urls.py__

>       from django.urls import path
>       from .views import user_login
>      
>       urlpatterns=[
>          path('login/',user_login, name='user_login'),
>        ]

### Logout
__mylogin>views.py__
>      from django.contrib.auth import authenticate, login,logout
>
>      def logout_user(request):
>         logout(request)
>         return redirect('user_login') 

__mylogin>urls.py__

>       from django.urls import path
>       from .views import user_login,logout_user
>      
>       urlpatterns=[
>          path('login/',user_login, name='user_login'),
>        ]

### Authenticate
__mulogin>forms.py__
>      from django import forms
>      from django.contrib.auth.models import User
>
>      class UserRegistrForm(forms.ModelForm):
>          password=forms.CharField(label='password', widget=forms.PasswordInput)
>          password2=forms.CharField(label='password tekshiring', widget=forms.PasswordInput)
>          class Meta:
>              model=User
>              fields=['username', 'first_name', 'email']
>
>          def clean_password2(self):
>              cd =self.changed_data
>              if cd['password']!=cd['pasword2']:
>                 raise forms.ValidationError('Passwor o\'xshashemas!')
>              return  cd['password2']
__mulogin>views.py__
>      from django.shortcuts import render,redirect
>      from django.http import HttpResponse
>      from django.contrib.auth import authenticate, login,logout
>      from .forms import LoginForm, UserRegistrForm
>      def Registr(request):
>          if request.method=='POST':
>              user_form=UserRegistrForm(request.POST)
>              if user_form.is_valid():
>                  naw_user= user_form.save(commit=False)
>                  naw_user=user_form.set_password(
>                      user_form.cleaned_data['password']
>                  )
>                  naw_user.save()
>                  login(request, naw_user)
>                  return render(request, 'register_done.html', {'naw_user':naw_user})
>              
>          else:
>              user_form=UserRegistrForm()
>          return render(request, 'registr.html',{'user_form':user_form})

__mylogin>urls.py__

>      from django.urls import path
>      from .views import user_login, Registr, logout_user
>      
>      urlpatterns=[
>          path('login/',user_login, name='user_login'),
>          path('registr/',Registr, name='registr'),
>          path('logout/',logout_user, name='logout'),
>      ]