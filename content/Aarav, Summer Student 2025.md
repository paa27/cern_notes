- [x] #task ABTEF presentation by Aarav 🔼 📅 2025-08-12 ✅ 2025-08-05
# Resources

- Repo: https://gitlab.cern.ch/vuillemq/summer-student-program-2025
- Attributes needed for survey:
~~~python
# Extract angle and tilt from elements

tt = line.get_table(attr = True)

angle = tt.angle_rad

tilt = tt.rot_s_rad

drift_length = tt.length.copy()

drift_length[~tt.isthick] = 0
~~~

- To get the correct survery behaviour, it seems like we just need to have the correct values for `angle_rad`, `rot_s_rad` and `length` as attributes of our element.

- To get the correct tracking method, things are more complicated. The closest to what we need might be this c-function (track_curved_exact_bend_single_particle) in [this file](https://github.com/xsuite/xtrack/blob/main/xtrack/beam_elements/elements_src/track_magnet_drift.h#L215)
~~~
GPUFUN
void track_curved_exact_bend_single_particle(
    LocalParticle* part,  // LocalParticle to track
    const double length,  // length of the element
    const double k0,      // normal dipole strength
    const double h        // curvature
) {

    // Here we assume that the caller has ensured h != 0

    double const k0_chi = k0 * LocalParticle_get_chi(part);

    if (fabs(k0_chi) < 1e-8) {
        track_polar_drift_single_particle(part, length, h);
        return;
    }

    const double rvv = LocalParticle_get_rvv(part);
    // Particle coordinates
    const double x = LocalParticle_get_x(part);
    const double y = LocalParticle_get_y(part);
    const double px = LocalParticle_get_px(part);
    const double py = LocalParticle_get_py(part);
    const double s = length;

    const double one_plus_delta = LocalParticle_get_delta(part) + 1.0;
    const double A = 1.0 / sqrt(POW2(one_plus_delta) - POW2(py));
    const double pz = sqrt(POW2(one_plus_delta) - POW2(px) - POW2(py));

    double new_x, new_px, new_y, delta_ell;

    // The case for non-zero curvature, s is arc length
    // Useful constants
    const double C = pz - k0_chi * ((1 / h) + x);
    new_px = px * cos(s * h) + C * sin(s * h);
    double const new_pz = sqrt(POW2(one_plus_delta) - POW2(new_px) - POW2(py));
    // double const d_new_px_ds = new_px / new_pz;

    const double d_new_px_ds = C * h * cos(h * s) - h * px * sin(h * s);

    // Update particle coordinates
    new_x = (new_pz * h - d_new_px_ds - k0_chi) / (h * k0_chi);
    const double D = asin(A * px) - asin(A * new_px);
    new_y = y + ((py * s) / (k0_chi / h)) + (py / k0_chi) * D;

    delta_ell = ((one_plus_delta * s * h) / k0_chi) + (one_plus_delta / k0_chi) * D;

    // Update Particles object
    LocalParticle_set_x(part, new_x);
    LocalParticle_set_px(part, new_px);
    LocalParticle_set_y(part, new_y);
    LocalParticle_add_to_zeta(part, length - delta_ell / rvv);
    LocalParticle_add_to_s(part, s);
}
~~~

# Project

Title: Modelling of electrostatic devices for beam transport studies in the ISOLDE Low-Energy facility.

Project Proposal:

The ISOLDE Low-Energy facility relies on electrostatic quadrupoles and benders to transport radioactive beams from production targets to experimental stations. As proton requests and user demands continue to grow, the development of advanced beam transport models will be essential to maximize the facility's efficiency. Recent efforts have demonstrated promising agreement between simulations and measurement data. However, further work is required to incorporate the modeling of electrostatic elements into cutting-edge simulation frameworks such as **xsuite**.

This project will focus on constructing a detailed 3D model of the ISOLDE bender using CST Studio and exploring strategies to integrate it into **xsuite**. The same methodology could potentially be applied to other electrostatic elements across CERN, such as those in the AD complex, broadening the impact of the study.

Project Training Value:

The student will learn the basics of accelerator physics and electromagnetic modelling, and have the opportunity to apply it to a practical problem in the improvement of beam transport in a CERN facility. The student will become acquainted with relevant modelling tools and characterisation techniques commonly applied for accelerators, as well as the necessary theory. The student will get a feel for what is like to work at a large-scale accelerator laboratory in a truly international environment. The student will be able to work with experts in different fields including beam physics, accelerator operation and engineering. There is plenty of freedom for the student to take initiative and make a significant contribution to CERN.

# Candidate selection

Alba -> weakish... Not much project experience demonstrating her control of 3D software
Giovanna look OK
Joel not much
Lucie not much
Rainer -> not so confident about python skills...
Rime no practical experience
Siobann OK, but grades not great?
Thillo not much.

General guidelines: 
- Look for students with decent grades.
- background in engineering, physics.
- At least one practical project (preferably work experience or student researcher) that demonstrates strong coding abilities in python and motivation for difficult problems.
- Careful with individual projects: many times copy-pastas of youtube tutorials or ChatGPT outputs...
- I would not worry too much about CST/3D experience. The GUIs are quite intuitive and they will have direct support from experts in the group.

Ranking:
- Strong (S).
- Mid (M).
- Weak (W).


Venumi -> Good work experience in designing 3D, E&M devices. I'd fear that some python would be lacking. I never heard of this university in MA and GPA not included. How do the grades and rec letters look? (M)
Alba -> weak resume, towards bottom of pile. (W)
Chaima -> Seem motivated. Experience + projects. I worry that her work experience does not include python explicitly, but perhaps not relevant. (M/S)
Rainer Pereira -> Looks Ok in terms of skills, but no relevant work experience? (W/M)
Thillo -> Seems like a strong programmer, perhaps will struggle on physics part of project? (M)
Lucie -> weak resume, towards bottom of pile. (W)
Athanasios -> good grades, but I'm not getting much in terms of practical projects. The linked paper on arxiv does not ahve much meat and the experience is mostly a list of affiliations. (W/M)
Giovanna -> seems good, although she went for an overwhelming amount of info. But she seems to have coding experience and practical experience in a lab. I'd wonder about grades. (M/S)
ROBYN -> Decent experience, but no explicit hardcore coding. I'd wonder about transcripts and rec letters. -> (M)
Siobann -> Good school, some interesting projects, but no relevant actual work experience. Always hard to judge how far they took their own projects. (W/M)
Bédis -> Fine CV. I worry that they are more theoretically minded, but they have experience in working in a real lab, which is good + some coding. (M/S)
Rime -> weak resume, towards bottom of the pile. (W)
Carlos -> Links github, but his projects only have a README file and a .gitignore... Not very inspiring.  Good grades and lots of keywords (Deep Learning, etc.) in projects. Overall OK. (M)
Ramon -> Looks strong in terms of theory and education, but I'd worry that strong coding would be lacking. (M)
Joel -> Not much. Good school and relevant keywords, but projects seem a bit like single weekend exercises. (W)
AYOUB -> Fine, nothing outstanding. (W/M)
julian sonpar -> Strong candidate in terms of experience: CST R&D in Dassault + lab experience in Frankfurt. I wonder about their grades, but education also looks OK. Weird CV formatting, but OK... (S)
Aarav Sindhwad -> seems strong, good GPA, good university, student research experience, python and CST. (S)

# CST installation

From the CERN network, go to

/dfs/Applications/CST/update_license

Then, copy the license number, in my case:

![[image_20250123.png]]

As long as the student is connected to the CERN network, they should be able to use CST.

# Meetings

## initial chat 20250616

- Quentin to simplify the example
- Aarav to set up remote desktop and contact francesco for ABT computing group
- 