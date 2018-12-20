# Create an extension buildpack to register and enable modules in Cloud Foundry apps.

The steps to follow are:
1) Zip up the native module DLL
2) Calculate SHA256 of the zipfile by using a utility like `shasum`
3) Upload the zipfile to publicly available URL. (The buildpack will need the URL to download your DLL)
4) Follow this [documentation](https://docs.pivotal.io/pivotalcf/2-3/buildpacks/hwc/extension-buildpack.html) to create a new extension buildpack
5) Update your buildpack's manifest.yml with your dependency. Include the URL, SHA256, name, and version of each DLL, as well as the stack `windows2016`
```
// here is the dependencies section of an example manifest.yml
...
dependencies:
- name: MODULE-NAME
  uri: ZIP-URI
  sha256: ZIP-SHA256
  version: DLL-VERSION
  cf_stacks:
  - windows2016
...
 ```
6) Replace `supply.go` in your buildpack (`src/<buildpack-name>/supply/supply.go`) with the one in this gist. 
7) Replace each `panic` with the correct information
8) Remove `BP_DEBUG` and `debugDumpFileTree` calls before committing
9) Build and upload your buildpack as described in the [buildpack extension documentation](https://docs.pivotal.io/pivotalcf/2-3/buildpacks/hwc/extension-buildpack.html)
 
### supply.go 
```go
package supply

import (
	"fmt"
	"io"
	"os"
	"path/filepath"

	"github.com/cloudfoundry/libbuildpack"
)

type Stager interface {
	//Docs: See more options at https://github.com/cloudfoundry/libbuildpack/blob/master/stager.go
	BuildDir() string
	DepDir() string
	DepsIdx() string
	DepsDir() string
	WriteProfileD(scriptName, scriptContents string) error // expose ability to add scripts to .profile.d directory
}

type Manifest interface {
	//Docs: See more options at https://github.com/cloudfoundry/libbuildpack/blob/master/manifest.go
	AllDependencyVersions(string) []string
	DefaultVersion(string) (libbuildpack.Dependency, error)
}

type Installer interface {
	//Docs: See more options at https://github.com/cloudfoundry/libbuildpack/blob/master/installer.go
	InstallDependency(libbuildpack.Dependency, string) error
	InstallOnlyVersion(string, string) error
}

type Command interface {
	//Docs: See more options at https://github.com/cloudfoundry/libbuildpack/blob/master/command.go
	Execute(string, io.Writer, io.Writer, string, ...string) error
	Output(dir string, program string, args ...string) (string, error)
}

type Supplier struct {
	Manifest  Manifest
	Installer Installer
	Stager    Stager
	Command   Command
	Log       *libbuildpack.Logger
}

func (s *Supplier) Run() error {
	os.Setenv("BP_DEBUG", "true") // Remove before commit
	var err error

	moduleName := panic("name of module in IIS")
	moduleFile := panic("DLL file to register with IIS")

	dependencyNameFromManifest := panic("Enter the dependency name from the manifest.yml")
	dependencyVersionFromManifest := panic("Enter the dependency version from the manifest.yml")

	s.Log.BeginStep("Supplying %s", dependencyNameFromManifest)
	
	dependency := libbuildpack.Dependency{Name: dependencyNameFromManifest, Version: dependencyVersionFromManifest}

	// Place your DLL files onto the filesystem
	dllSourcePath := filepath.Join(s.Stager.DepDir(), moduleName, moduleFile)
	s.Log.Debug("DLL source path: %s", dllSourcePath)
	err = s.Installer.InstallDependency(dependency, filepath.Dir(dllSourcePath))
	if err != nil {
		s.debugDumpFileTree()
		return err
	}
	s.debugDumpFileTree()

	dllLinkTargetPath := filepath.Join(s.Stager.DepDir(), "hwc", "native-modules", moduleName, moduleFile)

	// Create directory with the name of the module you want to include in IIS
	err = os.MkdirAll(filepath.Dir(dllLinkTargetPath), 0777)
	if err != nil {
		s.debugDumpFileTree()
		return err
	}

	// Add a hardlink to the DLL file you wish to associate with that name
	s.Log.Debug("DLL link target path: %s", dllLinkTargetPath)
	err = os.Link(dllSourcePath, dllLinkTargetPath)
	if err != nil {
		s.debugDumpFileTree()
		return err
	}
	s.debugDumpFileTree()

	s.Log.Debug("Writing Profile.D script to set environment variable")

	// Tell HWC where it can pick up the modules you have included
	profileEnvContent := fmt.Sprintf(
		"set HWC_NATIVE_MODULES=%s",
		filepath.Join("%DEPS_DIR%", s.Stager.DepsIdx(), "hwc", "native-modules"),
	)
	err = s.Stager.WriteProfileD("hwc_native_modules.bat", profileEnvContent)
	if err != nil {
		s.debugDumpFileTree()
		return err
	}
	s.debugDumpFileTree()

	return nil
}

func (s *Supplier) debugDumpFileTree() {
	s.Log.Debug("Dumping file listing of DepsDir")

	_ = filepath.Walk(filepath.Dir(s.Stager.DepsDir()),
		func(path string, info os.FileInfo, err error) error {
			if err != nil {
				return err
			}
			s.Log.Debug("file: %s", path)
			return nil
		})
}
```