tags: 
links: [[ABT]]


job posting: https://smrtr.io/rYzy6
my access: https://www.smartrecruiters.com/app/jobs/details/3b738eb3-fedd-41d2-a7da-9adac9221346/people


# Candidates
- 1. Brendan Devlin-Hill -> xABT brendan.devlin-hill@york.ac.uk
- 1. Kristina: xCERN, P&G intern, ML and AI
- 1. Carlo: impressive PhD thesis
- 1. Dominik: exCERN Summer and Technical. Python experience
- 1. Marguerita: 

- 2. Alessandro Contri -> computational physics model
- 2. James: software engineer with physics Msc
- 3. Nathan: physics Msc and scientific programmer, some software engineering skills
- Stefan: physics PhD, experience coding algos in C++ and Python



# Interview process
First interview: 
- I introduce myself.
- CV review.
- 10 min presentation: solving technical challenge, using code + physics/engineering.
- Qs on the presentation + CV.
- Qs back from the candidate.

Second (final) interview:
- Take home pendulum coding challenge: can use AI tools, anything, but need to be able to explain afterwards!
- Send code 1 day before interview. Can use slides or any supporting materials.

Hi ___,

I’m Pablo from the ABT team at CERN. I saw your application for the Computational Physicist role and would like to invite you for an interview next week.

The interview will include:

1. Introductions
2. A 10-minute presentation on your professional background, focusing on a challenging technical problem you’ve worked on
3. Discussion and questions

Please let me know your availability for next week.

Cheers,  
Pablo

## Questions for first interview
- Can you talk about a challenging time-constrained task that you faced in the past?
- Can you talk about a situation where you needed to collaborate with people with different expertise?
- You had a great idea to improve beam quality, but you need to know if a particular piece of hardware, e.g. a magnet, can reach the fields that you request. How would you approach it?
- You started a lunch discussion with your colleague, which ended in a somewhat strong argument. You would like your colleague to help you set up some simulation, since they are an expert on this particular framework. How would you proceed?
- What do you find interesting about this role?

Kristina:
- You have not completed your PhD. Haver you abandoned it?

### Carlo
- Impressive accumulation of accelerator physics, SW and ML
- Decent answer on uncertainty estimation
- Not very clear explanation of the tangent space chaos indicator
- Good answer on how to deal with missing hardware specs -> try to find them himself, find expert, make sure expert understands the purpose of the test, talk with broader team, do not push too much on single person (pride will block things)
- Ideal start date Jan

### Kristina
- Lots of work with SOTA models
- Varied background
- Super long presentation
- Not very good explanation of distance between distributions
- Very good explanation of why GANs learn individual samples very well, but narrow distribution, while VAEs do the opposite
- Decent answer on how to deal with missing hardware specs -> first try to find different optimum in simulation, then contact expert, then "push" expert by escalating on the hierarchy. If hierarchy decides it is not urgent, it's also fine
- Ideal start date: any

### Margherita
- Strong theoretical and simulation background, with a lot of variation across domains
- Stayed well within time limits for presentation
- Helpful and open to new ideas
- No experience with real systems
- Time-constrained task -> submitting PhD
- Good approach to hypothetical conflict: try to find different optimum, discuss with experts
- Preferred start date: Feb 2026

### Dominik
- Extremely academic
- Very methodical
- Time-constrained challenge: submitting paper
- Struggled a bit to follow up with real world hypothetical


## Second interview

Hi ___,

I would like to invite you to the second and final interview. For this interview, I would send you a coding/physics challenge 5 days in advance, which you will have to submit the night before the day of the interview. 

If that works for you, please let me know your availability for a ~ 1h zoom interview (preferably for the week of September the 8th).

Cheers,
Pablo

Hi ,

After some deliberation, I have decided to go ahead with another candidate. I wish you best of luck with future activities.

Pablo

### Second interview challenges
[[FELL Challenge 2025]]

### Carlo
- Very impressively organized material and strong overall solution -> found alternating focusing solution via controller
- Worked with fully observable state (both position and angular velocity). Do you think this problem could work with a partially observable state?

- Friendly chat, he did not figure out the Hill's equation solution to the pendulum problem, but found some empirical solution
- He did not come up with conservation of energy solution to max kick question
- He claimed that the solution with partial observables would be impossible, but I think it is actually possible without any observation!

### Margherita

- Negative energy?
![[image_20250912.png]]
- Could we solve problem with partial information only?
- Walk me through the process of coming to this solution
- Most difficult part of the challenge?
- Could it make sense to have a=0 for a while? Look at this scenario! It looks like the perfect case for it:
![[image_20250912-2.png]]
- Looking at your figure for stability (snowflake), I wonder if it creates a fractal structure (e.g. a la Maldelbrot):
![[image_20250912-1.png]]
- Now that you thought about the problem for some time, is there anything you would try or do differently earlier in the project/if you had more time? (e.g. coordinate definition).

# Short description

- The selected candidate will develop modelling and optimisation tools for beam transfer processes. Such tools will be exploited for operational systems, as well as in the study of new concepts where applicable.

# Application process

[https://edh.cern.ch/Document/Personnel/PersonnelRequest/](https://edh.cern.ch/Document/Personnel/PersonnelRequest/ "https://edh.cern.ch/Document/Personnel/PersonnelRequest/")

## Long description I

Are you looking for an opportunity to combine physics, engineering and computation to develop solutions to accelerator-physics challenges? Our group, the Accelerator Beam Transfer (ABT) Group, is in charge of developing, operating and improving CERN's beam injection, extraction and transport systems. We are currently seeking a Research Fellow to join our team.  
  
In particular, you will play a pivotal role in developing modelling and optimisation tools for beam transfer processes. Such tools will be exploited for operational systems, as well as in the study of new concepts where applicable. 

We are looking for a candidate who is keen to integrate state-of-the-art approaches into our stack, such as differentiable physics models, Bayesian optimisation techniques, digital twins and continuous integration pipelines.
  
**Functions**  
  
As an accelerator physicist, you will participate in  
  
1. **Physics-Model Development:**  
- Build and deploy beamline models, employing state-of-the-art tracking codes such as xsuite and Cheetah.
  
2. **Collaboration Across Disciplines:**  
- Work closely with a team of experts in beam dynamics, instrumentation, machine operation and data management to carry out conceptual studies for future beamlines.

3. **Algorithms & Machine Learning**  
- Explore and test machine-learning approaches within the context of beamline modelling and measurements (differentiable models, Bayesian optimisation, digital twins and continuous integration).

## Long description II

**Join CERN as a Research Fellow in Beam Transfer Modelling and Optimisation**

Do you enjoy blending physics intuition with modern software tools? Would you like to tackle real-world challenges in one of the world’s most complex machines?

The **Accelerator Beam Transfer (ABT)** Group at CERN is responsible for the injection, extraction, and transfer of beams across the accelerator complex. We are looking for an **Experienced Graduate (QUEST)** to help develop next-generation modelling and optimisation tools for beam transfer processes, with applications both in daily machine operation and in the design of future beamlines.

This is an exciting opportunity to contribute to a growing software and modelling stack that integrates advanced beam dynamics with scalable, production-grade tools.

---

**Your Role**
As a Computational Physicist, you will:

1. **Develop Physics Models**
    - Build and refine beamline models using state-of-the-art tracking codes like **Xsuite** and **Cheetah**.
    - Contribute to the development of simulation workflows that can be reliably deployed for studies and operation.
        
2. **Collaborate Across Domains**
    - Work alongside experts in beam instrumentation, operations, control systems and data pipelines.
    - Support conceptual design studies for new injection/extraction lines in next-generation accelerators.
        
3. **Integrate Advanced Methods**
    - Explore machine learning and numerical optimisation techniques, such as:
        - Differentiable physics models
        - Bayesian optimisation
        - Digital twins for beamlines
        - Continuous integration & reproducible simulations

## Skills

- Experience with **physics modelling**, in particular beam dynamics and accelerator components
- Strong programming skills in **Python** 
- Good practices in **software engineering**: version control, CI/CD, testing
- Ability to work in **interdisciplinary teams** and communicate technical ideas clearly
- Familiarity with **numerical optimisation** and **machine learning** concepts.
