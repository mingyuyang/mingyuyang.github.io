---
layout: default
title: Home
permalink: /
custom_color: sky
custom_font: urbanist
scroll_top_btn:
  enable: true

# Hero Section
hero:
  title: Hi, I'm Ming!
  subtitle: I’m a tenure-track Assistant Teaching Professor at UC San Diego, in the Department of Cell and Developmental Biology. As a teaching-focused faculty member, my primary role (and passion) is teaching and designing undergraduate courses. I also research how students develop mechanistic reasoning and visual literacy, and I develop curricular materials to equip biologists with programming and quantitative skills. I love being in the classroom, and I care deeply about building a culture of joy and inclusion in my classes.
  button:
    label: Download my CV
    url: "assets/Mingyu Yang CV.pdf"
    class: btn btn-lg btn-primary rounded-pill
  image: /assets/img/photos/ming_headshot2.png
  image2x: /assets/img/photos/ming_headshot2.png
  
# Services Section
services:
  title: What am I teaching this year?
  service_items:
    - image: /assets/img/icons/seasons/fall.png
      image2x: /assets/img/icons/seasons/fall.png
      title: Fall 2026
      text: <ul> <li>BIPN 100 Human Physiology I</li> <li>BIPN 103 Human Anatomy w/ Lab</li></ul>
    - image: /assets/img/icons/seasons/winter.png
      image2x: /assets/img/icons/seasons/winter.png
      title: Winter 2027
      text: <ul> <li>BIPN 103 Human Anatomy w/ Lab</li></ul>
    - image: /assets/img/icons/seasons/spring.png
      image2x: /assets/img/icons/seasons/spring.png
      title: Spring 2027
      text: <ul> <li>BILD 005 Data Analysis & Design for Biologists</li><li>BGGN 277 Advanced Human Pathophysiology w/ Lab</li> </ul>




---

<style>
@media (max-width: 768px) {
  html {
    font-size: 85% !important;
  }
}
</style>

<div class="content-wrapper">
<header class="wrapper bg-light">
{% include components/navbar/navbar.html 
    topAlert=false
    wrapperClass="bg-soft-primary"
    classList="classic transparent navbar-light "
    logoAlt="logo-dark"
    otherClassList="ms-lg-4"
    otherBtn=true
    otherBtnClassList="btn btn-sm btn-primary rounded-pill"
    otherBtnText="Contact"
    otherBtnLink="mailto:ymy@ucsd.edu"  
%}
</header>
<!-- /header -->

{% include components/sections/demo21/hero.html %}
{% include components/sections/demo21/services.html %}



<section class="wrapper bg-light">
  <div class="container py-0 py-md-0 text-center">
    <div class="row">
      <div class="col-md-10 offset-md-1 col-lg-8 offset-lg-2">
      </div>
    </div>
    <div class="position-relative">
      <div class="shape rounded-circle bg-soft-blue rellax w-16 h-16" data-rellax-speed="1" style="bottom: -0.5rem; right: -2.2rem; z-index: 0;"></div>
      <div class="shape bg-dot yellow rellax w-16 h-17" data-rellax-speed="1" style="top: -0.5rem; left: -2.5rem; z-index: 0;"></div>
      <div class="row gx-md-5 gy-5 text-center">
        
        <div class="col-12">
          <div class="card shadow-lg">
            <div class="card-body text-start">
              <h3>Launching in Summer 2027: Physiology in Sydney</h3>
              <p>Want to spend five weeks studying biology in Australia? In Summer 2027, I'll be leading a <a href="https://studyabroad.ucsd.edu/students/programs/global-seminars/index.html">Global Seminar</a> that explores the physiology of breathing, digestion, and metabolism — complete with local field trips and immersive experiences. The program includes two courses:</p>
              <ul>
                <li><strong>BIPN 102</strong> Human Physiology II</li>
                <li><strong>BIPN 104</strong> Physiological Inquiry, a new course centered on clinical case studies and reading primary research papers</li>
              </ul>
              <p>To be eligible, you must have completed BIPN 100 (Human Physiology I) and <strong>not</strong> have already taken BIPN 102 (Human Physiology II). More details coming soon!  </p>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>
</section>


<br>
<br>
<br>

<section class="wrapper bg-light">
  <div class="container py-0 py-md-0">
    <div class="row text-center">

    </div>

    <div class="row">
      <h2 class="text-center">News</h2>
      <div class="col-12">
        <form class="filter-form mb-5">
          <div class="row">
            
            <div class="col-md-4 mb-0">
            </div>
            
            <div class="col-md-4 mb-0">
              <div class="form-select-wrapper">
                <select class="form-select" id="yearFilter" aria-label="">
                  <option value="">Filter by academic year</option>

                  <option value="26-27">26-27</option>

                  <option value="25-26">25-26</option>

                  <option value="24-25">24-25</option>

                  <option value="23-24">23-24</option>
                  
                </select>
              </div>
            </div>
            
            <div class="col-md-4 mb-0">
            </div>
            
          </div>
        </form>

        
        <div class="job-list mb-10">

<div class="job-item card border-0 bg-transparent mb-4" data-year="26-27">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Oct 2026</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
            I gave my first invited research seminar in the Department of Botany at the University of British Columbia.
          </div>
        </div>

      </div>
    </div>

  </div>
</div>

<div class="job-item card border-0 bg-transparent mb-4" data-year="25-26">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Jun 2026</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
            I received the Outstanding Teaching Award from both Eleanor Rooosevelt College and Thurgood Marshall College. I feel incredibly grateful to have been nominated by this year's graduating seniors! 
          </div>
        </div>

      </div>
    </div>

  </div>
</div>

<div class="job-item card border-0 bg-transparent mb-4" data-year="25-26">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Apr 2026</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
            Our paper on biology students’ reasoning about ATP and bonding was published in the Journal of Microbiology & Biology Education.
          </div>
        </div>

      </div>
    </div>

  </div>
</div>


<div class="job-item card border-0 bg-transparent mb-4" data-year="25-26">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Jan 2026</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
            Heidi, my undergraduate research mentee, presented a short talk at SABER West examining how the visuals used in biology courses may shape students’ reasoning in chemistry.
          </div>
        </div>

      </div>
    </div>

  </div>
</div>

<div class="job-item card border-0 bg-transparent mb-4" data-year="25-26">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Sep 2025</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
           I gave a talk at UCSD Biology's Innovations in Teaching Symposium about my education research projects.
          </div>
        </div>

      </div>
    </div>

  </div>
</div>

<div class="job-item card border-0 bg-transparent mb-4" data-year="25-26">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Aug 2025</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
           This quarter, Carlos Rojo and I are launching BIPN 103 (Human Anatomy). We're so excited to offer an undergraduate anatomy course for the first time at UCSD!
          </div>
        </div>

      </div>
    </div>

  </div>
</div>

<div class="job-item card border-0 bg-transparent mb-4" data-year="24-25">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>May 2025</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
           Heidi, my first undergraduate research mentee at UCSD, presented her research at the Summer Research Conference (SRC)! Heidi's project explored how students reconcile their conflicting disciplinary ideas about chemical bonding.
          </div>
        </div>

      </div>
    </div>

  </div>
</div>

<div class="job-item card border-0 bg-transparent mb-4" data-year="24-25">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>May 2025</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
           Our paper about visual representations of bonding and energy is published in Biochemistry and Molecular Biology Education (BAMBED).
          </div>
        </div>

      </div>
    </div>

  </div>
</div>


 <div class="job-item card border-0 bg-transparent mb-4" data-year="24-25">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Jan 2025</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
           I gave a talk at SABER West on how visual representations of ATP shape students' chemical reasoning. 
          </div>
        </div>

      </div>
    </div>

  </div>
</div> 

 <div class="job-item card border-0 bg-transparent mb-4" data-year="24-25">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Jan 2025</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
           It's my first quarter teaching at UCSD! This quarter, I'm teaching BIPN 100 (Human Physiology I).
          </div>
        </div>

      </div>
    </div>

  </div>
</div> 

 <div class="job-item card border-0 bg-transparent mb-4" data-year="24-25">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>Nov 2024</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
           I started my faculty position as a tenure-track Assistant Teaching Professor at UC San Diego.
          </div>
        </div>

      </div>
    </div>

  </div>
</div> 

 <div class="job-item card border-0 bg-transparent mb-4" data-year="23-24">
  <div class="card-body p-2">

    <div class="row justify-content-center">   
      <div class="col-11 col-lg-11">           
        <div class="row g-4 align-items-center">
          <div class="col-2 text-body d-flex align-items-center">
            <strong>May 2024</strong>
          </div>
          <div class="col-10 text-body d-flex align-items-center">
           I defended my PhD thesis and graduated from MIT!
          </div>
        </div>

      </div>
    </div>

</div>
</div>
</div>
</div>



</div>
</div>
</section>

<p></p>    
<p></p>            
<script>
const year = document.getElementById('yearFilter');
const items = document.querySelectorAll('.job-item');

year.addEventListener('change', () => {
  const y = year.value;

  items.forEach(item => {
    // Show item if year matches or if no year selected
    item.style.display = !y || item.dataset.year === y ? '' : 'none';
  });
});
</script>

</div>
<div class="d-none d-md-block">
  {% include components/footer/footer.html 
    style="minimal"
    bg_color="bg-navy"
    text_color="text-inverse" 
    cta=false
    newsletter=false
    container_padding="pt-10 pb-10"
  %}
</div>