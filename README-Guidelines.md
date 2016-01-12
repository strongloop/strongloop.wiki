Every StrongLoop module will have a README.md.  

For modules that are intended to be used "standalone", the README should provide information on how to use the module.  If the module is normally not used by itself, but rather as part of a larger set of modules, then it should link to other documentation that describes how it is used.

Normally, the README should not be more than a few screens long.  If you need to provide additional information, create a `docs` directory containing additional markdown files with further details.

The purpose of the README is:

- Explain the purpose of the module and how to use it (but see above).
- Give a "good impression" of IBM/StrongLoop software, dev practices, etc.
- Landing page to direct people to docs and other information resources.  Note that for modules published to npm, the README also appears in the npmjs.com package page.
- Promote SEO and other mind-share.  
- Encourage community OS contributions and participation

The README should have the following sections:

- **Summary**: A one-sentence description of what the module does.  This should be the same as the npmjs.org blurb (which comes from the description property of package.json).  Since npm doesn't handle markdown for the blurb, avoid using markdown in the summary sentence.
- **Overview**: A paragraph with more high-level information on what the module does, what problems it solves, why one would use it and how, etc.  For larger modules, this would include a bullet-list of features.  
- **Installation**:  Typically this is just
      `npm install module-name`
    But include any other steps or requirements.  
- **Basic use**:  
 - Focus should be on using the module on its own, independently of other modules.  StrongLoop documentation will describe how to use it with other modules (as part of the larger framework). 
 - Start with a very simple example in the README, then link to further examples in the `/examples` directory, if provided.  
 - Briefly explain the most common use cases.
- **Related resources** (optional): Link to other docs, relevant blog posts, other relevant modules.
- **Contributions** - Information relevant to contributors, including any specific steps needed to setup the development and test environment.  Link to a common document such as https://github.com/strongloop/loopback/blob/master/CONTRIBUTING.md.  Suggested blurb: 

> IBM/StrongLoop is an active supporter of open source and welcomes contributions to our projects as well as those of the Node.js community in general. For more information on how to contribute please refer to the [Contribution Guide](https://github.com/strongloop/loopback/blob/master/CONTRIBUTING.md).

- **Tests**: What tests are included; how to run them. The convention for running tests is `npm test`.  All our projects should follow this convention.
- **Contributors**: Names of module "owners" (SL lead developers) and other developers who have contributed.
- **License** - Link to the license, with a short description of what it is (i.e. "MIT License", "StrongLoop License", "Dual License", etc.)