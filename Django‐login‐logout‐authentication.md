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

>      from django.urls import path, include
>
>      urlpatterns = [
>       path('admin/', admin.site.urls),
>       path('',include('mylogin.urls')),
>      ]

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
