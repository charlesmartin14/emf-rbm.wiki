Welcome to the emf-rbm wiki!

You can see that this stuff is hard to get right...and small changes in the initial conditions changes the qualitative behavior of the algorithm

I can compare to a baseline RBM by using the RBM features in a multi-class classifier (50 classes, SVM)



Baseline Omniglot RBM w/CD  accuracy rate ~ 0.30

Omniglot EMF RBM (second order)   accuracy rate ~ 0.27

I assume the EMF RBM is lower because of the initial convex relaxation--but perhaps it would perform better at high order ?


Omniglot EMF RBM variations in initial conditions

Good: solver works for a while, but needs early stopping


rbm = emf_rbm.EMF_RBM(verbose=True, monitor=True, learning_rate=0.1, neq_steps=5, n_iter=20, batch_size=10, weight_decay='L1')

see
EMF_RBM_Ominglot-20.ipynb


Bad: Solver fails

rbm = emf_rbm.EMF_RBM(verbose=True, monitor=True, neq_steps=10, learning_rate=0.1, n_iter=100, batch_size=10, weight_decay='L1', decay=0.5 )

