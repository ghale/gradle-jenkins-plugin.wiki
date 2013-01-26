This plugin allows you to maintain jenkins job configurations in source control and apply them to a Jenkins server via gradle.  Jobs can be stored as straight xml files, xml strings, or as markup builder closures.  Job templates can be defined that can then be manipulated in Groovy XmlSlurper fashion such that multiple jobs can be generated off of a single template definition.

Powerful use of this plugin requires intimate knowledge of a job's config.xml.  A standard use case would be to configure a job in Jenkins, download the config.xml and store it in source control. The xml could then be manipulated at runtime to customize the job based on values from the gradle configuration, configure multiple jobs and/or apply them to multiple servers.  Additionally, purely programmatic configuration of a job is also possible (ie without the use of stored xml).
  
# Adding the Plugin
        buildscript {
                repositories { mavenCentral() }
                dependencies {
                        classpath('com.terrafolio:gradle-jenkins-plugin:0.2.0')
                }
        }

Examples
========
This first example shows a very simple case where the jenkins job is stored as an xml file and applied to the server as is.

	apply plugin: 'jenkins'
	
	jenkins {
	        servers {
	                testing {
	                        url 'http://jenkins.somewhere.com:8080'
	                        secure true         // optional
	                        username "testuser" // optional
	                        password "testpass" // optional
	                }
	        }
	        
	        defaultServer servers.testing // optional
	        jobs {
	        		test {
	        				server servers.testing
	        				definition {
	        					name "Build ${project.name}"
	        					xml file('config.xml')
	        				}
	        		}
	        }
	}
	        			
	
The following gradle file demonstrates the use of templates.  It uses a single template xml file (downloaded straight from <JOB_URL>/api/config.xml) and then generates two new jobs - one for the master branch of a git repository and one for the develop branch.  For each, it uses a closure to override the template to 1) disable the job, 2) set a custom workspace, 3) set the repository url, and 4) set the branch name in the SCM configuration. 

	apply plugin: 'jenkins'
	
	jenkins {
	        servers {
	                testing {
	                        url 'http://jenkins.somewhere.com:8080'
	                        secure true         // optional
	                        username "testuser" // optional
	                        password "testpass" // optional
	                }
	        }
	
	        templates {
	                build {
	                        xml file('build-template.xml')
	                }
	        } 
	
	        defaultServer servers.testing // optional 
	        jobs {
	                [ 'master', 'develop' ].each { branchName ->
	                        "build_${branchName}" {
	                        		server servers.testing // optional
	                                definition {
	                                        name "Build ${project.name} (${branchName})"
	                                        xml templates.build.override { projectXml ->
	                                                projectXml.disabled = 'true'
	                                                projectXml.customWorkspace = "/build/${branchName}/${project.name}"
	                                                projectXml.scm.userRemoteConfigs.'hudson.plugins.git.UserRemoteConfig'.url = "git@gitserver:${project.name}.git"
	                                                projectXml.scm.branches.replaceNode { node ->
	                                                        branches() {
	                                                                'hudson.plugins.git.BranchSpec'() {
	                                                                        name([:], "*/${branchName}")
	                                                                }
	                                                        }
	                                                }
	                                        }
	                                }
	                        }
	                }
	        }
	}

The following example shows the use of server-specific configurations.  Note that the closure added to the server directive is the same as added for job.definition.

	apply plugin: 'jenkins'
	
	jenkins {
		servers {
			test1 { url 'http://jenkins1.somewhere.com' }
			test2 { url 'http://jenkins2.somewhere.com' }
		}
		
		jobs {
			build {
				server servers.test1, {
					name 'Build for test1' // optional
					xml override { projectXml ->
						projectXml.description = 'This build is for test1'
					}
				}
				
				server servers.test2, {
					name 'Build for test2' // optional
					xml override { projectXml ->
						projectXml.description = 'This build is for test2'
					}
				}
				
				definition {
					name 'Build job'
					xml file('config.xml')
				}
			}
		}
	}

Note that server-specific configurations are always applied last.  For instance, if you had a job that used a template and then overrode the template, those overrides would be evaluated first (regardless of order in the script) and the server-specific overrides would occur last.

Configuration
=============
The following conventions are added by this plugin:

- **jenkins** - The main configuration closure contains servers, templates, jobs and (optionally) a defaultServer definition.
	- **servers** - Definitions of jenkins servers where jobs can be applied.  Each named server can define several fields: 
		- **url** - The url to the jenkins instance. 
		- **username** - The username to use (must have admin privileges). (Optional)
		- **password** - The password to use. (Optional)
		- **secure** - Whether or not the server is secured (requiring username and password).  If username and password are not defined, and secure is set to true, they will be prompted for on the console.  If no console is available, an exception will be thrown.  In the event that the secure field is set to false, empty values for username and password are allowed and no prompting will occur. (Optional, default = true)
	- **defaultServer** - The default server to use when a job does not specify a server.  If a defaultServer is not defined, then each job must specify the server it should be applied to. (Optional)
  
  
	- **templates** - Definitions of jobs that can be used as templates for concrete jobs.  Each named template defines one field:
		- **xml** - The config.xml to use as a template for defining jobs.  This field can accept a String, a File, or a Groovy MarkupBuilder closure.
  
	- **jobs** - Definitions of concrete jobs.  Each named job defines several fields:
		- **server** - The server the job should be applied to and the job definition.  If the server is not configured it will use the server defined by defaultServer.  Multiple "server" declarations causes the job to be applied to multiple servers.  You can also add a closure argument to do server-specific configuration.  The closure has the same configuration as the closure for definition below.(Optional) 
		- **definition** - The definition of the actual job.  This closure defines the following fields:
			- **name** - The name of the job on the Jenkins server. 
			- **xml** - The config.xml that defines the job.  This field accepts a String, a File, or a Groovy MarkupBuilder closure.  Additionally, if a template is defined, you can use the override method on the template which accepts a closure to manipulate the content.  The GPathResult from an XMLSlurper is passed to the closure for manipulation.  See http://groovy.codehaus.org/Updating+XML+with+XmlSlurper for info on using XMLSlurper GPathResults to manipulate xml.


# Tasks
The plugin applies two tasks to the project.  Both tasks operate on all defined jobs. 
- **updateJenkinsJobs** - Creates or updates jobs on the server(s).  
- **deleteJenkinsJobs** - Deletes the jobs from the server(s).  

### Filtering by job
You can filter which jobs are operated on by setting the "jenkinsJobFilter" property on the build to a regex matching the job name.  The most likely case is that you will want to do this from the command line (e.g. -PjenkinsJobFilter="build.*").  The name the regex matches against is the name of the job in gradle, not the name of the project in Jenkins.  For instance:
```
	jobs {
		build_lib_1 {
			server servers.testing
			definition {
				name "Build Library 1"
				xml file("lib1-config.xml")
			}
		}
		
		build_lib_2 {
			...
		}
		
		build_war_1 {
			...
		}
		
		deploy_war_1 {
			...
		}
	}
```
If you used -PjenkinsJobFilter='.*war_1', it would match jobs build_war_1 and deploy_war_1 and only apply the changes to those jobs in Jenkins.  On the other hand, if you specified the regex as 'build_.*', it would match build_lib_1, build_lib_2, and build_war_1.

### Filtering by Server
You can filter which servers are operated on by setting the "jenkinsServerFilter" property on the build to a regex matching the server name.  The most likely case is that you will want to do this from the command line (e.g. -PjenkinsServerFilter="test.*").  For instance:

```
	servers {
		test_1 {
			...
		}
		
		test_2 {
			...
		}
		
		qa {
			...
		}
		
		prod {
			...
		}
	}
```
If you used -PjenkinsServerFilter='test.*', it would apply any jobs set up to run against test_1 or test_2.

Changelog
=========
### 0.3.0 Roadmap
- Check existing jobs for changes before applying
- Add support for retired jobs
- Add support for outputting job xml without applying it

### 0.2.0 (01/25/13)
- Add support for filtering jobs to operate against (instead of all jobs all the time).
- Add support for filtering servers to operate against (instead of all servers all the time).
- Add support for per-server configuration such that slightly different configurations can be deployed to different servers for the same job.

Suggestions, contributions and/or bug reports are welcome.  Please log any as a pull request or an issue in github (https://github.com/ghale/gradle-jenkins-plugin/issues).
 

              