# HOSPITALFORM
Hospital employee form 
{% load static %}
{% load crispy_forms_tags %}
<!DOCTYPE html>
<html lang="en">
<head>
 
</head>

<body>
  {% include 'header.html' %}

  {% block content %}

  <div style="width: 60%; padding-left:40%;">
    <form method="POST" action="" autocomplete="off">
      {% csrf_token %}
      {{form.EmployeeName | as_crispy_field }}
      <br />
      {{form.ContactNo | as_crispy_field }}
      <br />
      {{form.EmailId | as_crispy_field }}
      <br />
      {{form.HospitalName | as_crispy_field }}
      <br />

      {{form.UserName | as_crispy_field }}
      <br />
      {{form.Password | as_crispy_field }}
      <br />
      <button type="submit" class="w3-button w3-white w3-border w3-border-red w3-round-large">Submit</button>
    </form>
    {% endblock content %}
 
</body>

</html>
Header.html
{% load static %}
<!-- Back to top button -->
<div class="back-to-top"></div>

<header>

  <nav class="navbar navbar-expand-lg navbar-light shadow-sm">
    <div class="container">
      <a class="navbar-brand" href="#"><span class="text-primary">Welcome to our </span>Medical Transcription
        website</a>

      <form action="#">
        <div class="input-group input-navbar">
          <div class="input-group-prepend">
          </div>
        </div>
      </form>

      <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupport"
        aria-controls="navbarSupport" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarSupport">
        <ul class="navbar-nav ml-auto">
 

          <li class="nav-item">
            <a class="btn btn-primary ml-lg-3" href="{% url 'HospitalEmployeeTrans' %}">New Hospital User</a>
          </li>

          <li class="nav-item">
            <a class="btn btn-primary ml-lg-3" href="{% url 'Login' %}">Login</a>
          </li>
        </ul>
      </div> <!-- .navbar-collapse -->
    </div> <!-- .container -->
  </nav>
</header>
<div class="topbar">
  <div class="container">
    <div class="row">
      <div class="col-sm-8 text-sm">
        <div class="site-info">
          <a href="#"><span class="mai-call text-primary"></span> +91 924865520</a>
          <span class="divider">|</span>
          <a href="#"><span class="mai-mail text-primary"></span> xyz@gmail.com</a>
        </div>
      </div>
      <div class="col-sm-4 text-right text-sm">

      </div>
    </div>
  </div> <!-- .row -->
</div> <!-- .container -->
</div> <!-- .topbar -->

<div class="page-hero bg-image overlay-dark" style="background-image: url(../static/assets/img/bgimage1.jpg);">
  <div class="hero-section">
    <div class="container text-center wow zoomIn">
      <span class="subhead">Let's make your life happier</span>
      <h1 class="display-4">Healthy Living</h1>
      <a href="#" class="btn btn-primary">Let's Consult</a>
    </div>
  </div>
</div>

<div class="bg-light">
  <div class="page-section py-3 mt-md-n5 custom-index">
    <div class="container">
      <div class="row justify-content-center">
        <div class="col-md-4 py-3 py-md-0">
          <div class="card-service wow fadeInUp">
            <div class="circle-shape bg-secondary text-white">
              <span class="mai-chatbubbles-outline"></span>
            </div>
            <p><span>Chat</span> with a doctors</p>
          </div>
        </div>
        <div class="col-md-4 py-3 py-md-0">
          <div class="card-service wow fadeInUp">
            <div class="circle-shape bg-primary text-white">
              <span class="mai-shield-checkmark"></span>
            </div>
            <p><span>One</span>-Health Protection</p>
          </div>
        </div>
        <div class="col-md-4 py-3 py-md-0">
          <div class="card-service wow fadeInUp">
            <div class="circle-shape bg-accent text-white">
              <span class="mai-basket"></span>
            </div>
            <p><span>One</span>-Health Pharmacy</p>
          </div>
        </div>
      </div>
    </div>
  </div> <!-- .page-section -->



Models.py

class HospitalEmployeeMst(models.Model):
    EmployeeName =models.CharField(max_length=60)
    ContactNo =models.CharField(max_length=50)
    EmailId =models.CharField(max_length=60)
    UserName =models.CharField(max_length=50)
    Password =models.CharField(max_length=50)
    HospitalName = models.ForeignKey(HospitalInfo, on_delete=models.CASCADE)

Forms.py

class HospitalEmployeeForm(forms.ModelForm):
    Password = forms.CharField(widget=forms.PasswordInput)
#    exclude = ('Status',)

    class Meta:
        model=HospitalEmployeeMst
        fields ="_all_"

Views.py

def HospitalEmployeeTrans(request, id=0):
    if request.method == "GET":
        if (id == 0):
            form = HospitalEmployeeForm()
        else:
            Userid = HospitalEmployeeMst.objects.get(pk=id)
            form = HospitalEmployeeForm(instance=Userid)
        return render(request, "HospitalEmployeeForm.html", {'form': form})
    else:
        if (id == 0):
            form = HospitalEmployeeForm(request.POST)
        else:
            Userid = HospitalEmployeeMst.objects.get(pk=id)
            form = HospitalEmployeeForm(request.POST, instance=Userid)
        if (form.is_valid()):
            ContactNo = form.cleaned_data['ContactNo']
            if len(ContactNo)< 10 or len(ContactNo) > 10:
                return render(request,"msg3.html" )
#        return HttpResponse('Form saved')
       
            form.save()
        return redirect('HospitalEmployeeTrans')
