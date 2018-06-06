Here, I'm going to note things that could improve the modularity of the codebase. 

There are a lot of functions that need to create a new file or directory, and to pick the name, basically do this:

`target_path = os.path.join(self.project_path, tide_search_row.targetPath)                                                                 
            output_directory_name = str(uuid.uuid4().hex)                                                                                             
            while os.path.isdir(os.path.join(self.project_path, 'percolator_results', output_directory_name)):                                        
                output_directory_name = str(uuid.uuid4().hex)                                                                                         
            output_directory_tide = os.path.join(self.project_path, 'percolator_results', output_directory_name)                                      
            output_directory_db = os.path.join('percolator_results', output_directory_name)            `

I'd like to, eventually, create a more unified interface for accessing and creating files. 